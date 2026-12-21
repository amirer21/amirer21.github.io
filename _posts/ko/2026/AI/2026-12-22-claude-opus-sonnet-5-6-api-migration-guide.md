---
title: "Claude Opus 5.6·Sonnet 5.6 출시: API 가격과 전환 전 확인할 변경점"
description: "12월 21일 공개된 Claude Opus 5.6·Sonnet 5.6의 API 가격과 이용 조건, 구조화 출력 실패 처리, 추론 요약 스트리밍, Sonnet 추론 설정 및 Opus 데이터 보관 조건을 정리합니다."
date: '2026-12-22 08:25:00 +0900'
last_modified_at: '2026-12-22 08:34:00 +0900'
lang: ko
author_profile: true
read_time: true
comments: true
share: true
related: true
categories: [AI]
tags: [Anthropic, Claude, Opus 5.6, Sonnet 5.6, API 가격, 구조화 출력, AI 개발]
toc: true
toc_sticky: true
toc_label: 목차
article_section: AI
---

**Claude Opus 5.6·Sonnet 5.6으로 API 모델을 바꾸려면 가격보다 먼저 응답 처리 코드를 점검하셔야 합니다.** 두 모델은 구조화 출력의 스키마 일치를 더 이상 보장하지 않으며, 추론 요약을 보내는 시점도 달라졌습니다. Sonnet의 추론 설정과 Opus의 데이터 보관 조건까지 확인한 뒤 작은 범위에서 전환하는 편이 좋습니다.

Anthropic의 공식 발표일은 **2026년 12월 21일**입니다. 이 글은 **12월 22일 한국시간**에 공식 변경 내역과 API 문서를 확인한 정리입니다. 제품 실사용이나 성능 측정 결과를 담은 후기는 아닙니다.

## 핵심 요약: 모델 이름만 바꾸기 전에 볼 내용

Anthropic은 두 모델을 일반 제공, **GA**로 공개했습니다. Opus 5.6은 큰 코드베이스 조사와 복잡한 작업, Sonnet 5.6은 일상적인 코딩과 반복 업무에 초점을 맞춘다고 설명합니다. 이는 공급자의 제품 설명이며, 자신의 업무에서도 같은 성과가 나온다는 뜻은 아닙니다.

| 항목 | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| Claude Platform 모델 ID | `claude-opus-5-6` | `claude-sonnet-5-6` |
| 구조화 출력 | 스키마 일치 보장 변경 | 스키마 일치 보장 변경 |
| 추론 요약 | 추론 블록 종료 후 전달 | 추론 블록 종료 후 전달 |
| 별도 확인할 조건 | 데이터 보관·ZDR 자격 | 추론을 끌 수 없는 설정 변경 |

출처: [공식 출시 변경 내역](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)과 아래에 연결한 개별 변경 공지입니다.

공식 안내상 유료 플랜의 Claude 앱·Claude Code에서 두 모델을 이용할 수 있으며, Free 플랜의 Claude 앱에서는 Sonnet 5.6을 이용할 수 있습니다. Enterprise는 기본적으로 꺼져 있어 소유자가 활성화해야 합니다. 앱 플랜의 사용량과 API 과금은 구분해서 보세요. 한국 계정별 노출 여부나 한국어 성능은 이 글에서 직접 검증하지 않았습니다.

## 1. JSON 출력과 strict 도구 호출의 실패 처리를 추가하세요

가장 큰 전환 사항은 **Structured Outputs v2**입니다. [공식 공지](https://claude.com/changelog/structured-outputs-v2)는 Opus 5.6과 Sonnet 5.6에서 스키마 일치를 더 이상 보장하지 않으며, JSON 출력과 strict 도구 사용 모두에 적용된다고 설명합니다.

응답이 스키마에 맞지 않으면 새 종료 사유인 `schema_enforcement_failed`가 반환될 수 있습니다. Amazon Bedrock에서는 현재 같은 상황에 400 오류가 반환되므로 두 경우를 고려해야 합니다.

여기서 스키마는 **응답에 있어야 할 필드와 값의 형식에 대한 약속**입니다. JSON 문법을 읽을 수 있다는 사실과 필수 필드·타입이 맞는다는 사실은 다릅니다. 예를 들어 주문 수량 필드가 빠졌는데도 다음 처리로 넘기면, 모델 호출은 끝났어도 업무는 정상적으로 완료되지 않습니다.

애플리케이션에서는 다음 흐름을 준비해 보세요. 아래는 공식 응답 조건을 바탕으로 구성한 처리 설계 제안이며, 특정 SDK의 실행 코드는 아닙니다.

| 단계 | 확인할 내용 | 다음 처리 |
|---|---|---|
| API 응답 수신 | HTTP 오류와 종료 사유 | 실패 경로와 정상 응답 경로 분리 |
| 결과 검증 | JSON 파싱·필수 필드·타입·허용 값 | 검증 통과한 결과만 후속 처리 |
| 검증 실패 | 원래 요청과 오류 종류 | 제한된 재시도 또는 검토 대기 |
| 외부 도구 실행 | 검증된 인자와 실행 결과 | 실행 성공을 확인한 뒤 완료 표시 |

재시도할 때도 같은 도구 작업을 중복 실행하지 않도록 구분해야 합니다. 응답을 다시 생성하는 일과 결제·메일 발송 같은 외부 작업을 다시 수행하는 일은 서로 다른 단계입니다. 기존 서비스가 ‘응답을 받으면 바로 실행’하는 구조라면 이 부분부터 점검하시는 것이 좋습니다.

자세한 적용 범위는 [구조화 출력 문서](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)를 확인하세요.

## 2. 추론 요약이 늦게 온다고 전체 스트리밍이 사라진 것은 아닙니다

[공식 스트리밍 변경 공지](https://claude.com/changelog/thinking-summaries-no-longer-stream)에 따르면 두 모델의 추론 요약은 해당 추론 블록이 끝나면 한 번에 도착합니다. **최종 응답 텍스트의 스트리밍은 유지됩니다.**

따라서 추론 요약이 조금씩 도착할 때마다 화면을 갱신하던 서비스는 사용자에게 보이는 진행 표시를 다시 검토해야 합니다. 요약이 아직 없다는 이유만으로 오류나 멈춤으로 표시하지 않도록 하세요.

테스트에서는 다음 시간을 나누어 기록하면 좋습니다.

- 요청을 보낸 뒤 첫 진행 신호까지 걸린 시간
- 첫 답변 텍스트까지 걸린 시간
- 전체 답변이 끝날 때까지 걸린 시간

이렇게 구분하면 사용자가 느끼는 대기와 실제 작업 시간을 따로 볼 수 있습니다. 공식 공지는 진행 표시의 대안으로 스트리밍 토큰 수 기능도 언급하지만, 해당 기능은 베타이므로 기존 안정 기능처럼 전제하지 마세요.

## 3. Sonnet 5.6은 추론을 끄던 기존 요청과 호환되는지 확인하세요

[Sonnet 추론 변경 공지](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on)는 Sonnet 5.6에서 추론을 끌 수 없다고 안내합니다. 기존 요청의 `thinking.type`이 `between_tools`이면 400 오류가 납니다. 해당 설정을 쓰고 있다면 `adaptive`로 바꾸라는 것이 공식 안내입니다.

추론 토큰은 출력으로 과금됩니다. 토큰 사용량을 줄이려는 경우에는 `output_config.effort`로 낮은 노력 수준을 검토할 수 있지만, 설정을 낮췄다는 이유만으로 업무 정확도가 유지된다고 판단해서는 안 됩니다.

실제 전환 시에는 현재 사용하는 요청 설정을 먼저 목록으로 정리해 보세요. 같은 모델을 호출하더라도 채팅, 문서 추출, 도구 호출 경로가 서로 다른 옵션을 사용할 수 있습니다. 대표 요청 하나만 성공한 뒤 전체 기능을 전환하면 특정 경로의 400 오류를 놓치기 쉽습니다.

## 4. Opus 5.6의 데이터 보관 조건을 먼저 확인하세요

[Opus 데이터 보관 공지](https://claude.com/changelog/claude-opus-5-6-data-retention)는 직접 API와 클라우드 제공 경로 모두에서 기본적으로 데이터 보관이 필요하다고 설명합니다. Claude API에서 ZDR을 사용 중이지만 Opus 5.6의 적용 자격이 없다면, 보관을 켜기 전까지 요청이 오류로 끝날 수 있습니다.

**ZDR은 Zero Data Retention, 데이터 무보관 조건을 뜻합니다.** 기존 계약이나 설정이 새 모델에도 그대로 적용된다고 가정하지 말고 자격과 서비스 조건을 확인하세요. 이 글은 조직의 보관 설정을 변경하라고 권하는 안내가 아닙니다. 데이터 처리 조건이 맞지 않으면 그 조건을 충족할 때까지 기존 경로를 유지하는 판단도 필요합니다.

## API 가격: 단가는 같아도 작업 비용은 달라질 수 있습니다

다음은 **2026년 12월 22일 확인한 Claude API 기본 토큰 요금**입니다. 통화는 **미국 달러, USD**, 단위는 **100만 토큰당**입니다. Claude 앱 월 구독료, Fast mode나 별도 클라우드 상품의 요금표와 구분해야 합니다.

| 모델 | 입력 | 출력 |
|---|---:|---:|
| Claude Sonnet 5.6 | 2 USD | 10 USD |
| Claude Opus 5.6 | 4 USD | 20 USD |

공식 출시 공지는 5.5 버전과 입력·출력 토큰 단가가 같다고 안내합니다. 실제 단가는 [공식 API 가격표](https://platform.claude.com/docs/en/about-claude/pricing)에서 확인했습니다.

아래는 캐시와 별도 도구 비용을 제외하고, 입력 100,000토큰과 **과금 대상 전체 출력 20,000토큰**을 사용한다고 가정한 계산입니다. 화면에 보이는 답변 길이만으로 출력 사용량을 추정하지 마세요.

- Sonnet 5.6: 입력 0.20 USD + 출력 0.20 USD = **0.40 USD**
- Opus 5.6: 입력 0.40 USD + 출력 0.40 USD = **0.80 USD**

이는 같은 토큰 사용량을 가정한 산술 예시이며 실제 작업 견적이 아닙니다. 추론·재시도·도구 처리량이 달라지면 최종 비용도 달라집니다. 단가가 유지되었다는 사실을 호출 한 번이나 업무 한 건의 비용이 같다는 뜻으로 읽어서는 안 됩니다.

## 어떤 모델부터 시험할까요?

작은 버그 수정과 반복 문서 작업은 Sonnet, 여러 파일에 걸친 복잡한 조사 업무는 Opus를 먼저 시험하는 출발점을 잡을 수 있습니다. 이는 공급자의 제품 구분을 참고한 평가 순서이며 절대적인 성능 순위가 아닙니다.

기존 모델과 같은 입력·저장소 상태·정답 기준으로 비교해 보세요. 응답 품질뿐 아니라 스키마 실패, 400 오류, 대기 시간, 재시도와 전체 사용량을 함께 기록하는 편이 좋습니다. 코드 변경이라면 요청 범위를 지켰는지와 재현·회귀 검증 결과도 확인하세요.

전환을 결정할 때는 **대표 업무의 성공률, 전체 처리 시간, 실패를 포함한 비용**을 함께 보시면 됩니다. 이번 글은 서로 조건이 다른 벤치마크 점수로 모델의 우열을 단정하지 않습니다.

## 함께 읽을 글

- [Claude 비동기 도구 호출과 작업 완료 검증]({% post_url /ko/2026/AI/2026-12-14-claude-async-tools-agent-guide %}): 모델 응답과 실제 도구 작업의 완료를 구분하는 설계에 참고하실 수 있습니다.
- [Gemini Helium의 추론 단계와 API 비용]({% post_url /ko/2026/AI/2026-12-20-gemini-helium-api-thinking-cost-guide %}): 다른 모델을 검토할 때도 단가와 실제 사용량을 나누어 보실 수 있습니다.

## 공식 출처와 확인 기준일

확인 기준일은 **2026년 12월 22일, Asia/Seoul**입니다. 계정별 제공 범위와 요금·데이터 조건은 실제 전환 시 다시 확인하세요.

- [Claude Opus 5.6·Sonnet 5.6 출시 — 12월 21일](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)
- [구조화 출력 변경](https://claude.com/changelog/structured-outputs-v2), [상세 문서](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [추론 요약 스트리밍 변경](https://claude.com/changelog/thinking-summaries-no-longer-stream)
- [Sonnet 5.6 추론 설정 변경](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on)
- [Opus 5.6 데이터 보관 조건](https://claude.com/changelog/claude-opus-5-6-data-retention)
- [Claude API 가격표](https://platform.claude.com/docs/en/about-claude/pricing)

이 글은 AI의 도움으로 작성하고 공식 자료를 바탕으로 정리했습니다.
