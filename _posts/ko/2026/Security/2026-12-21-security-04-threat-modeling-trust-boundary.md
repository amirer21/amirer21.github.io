---
title: "[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기"
author_profile: true
read_time: true
comments: true
share: true
related: true
categories:
- Security
tags:
- Security
- CVE
- STRIDE
- ThreatModeling
- TrustBoundary
- Architecture
toc: true
toc_sticky: true
toc_label: 목차
description: "데이터 흐름도와 STRIDE를 사용해 공격 표면, 신뢰 경계, 보안 통제를 식별하는 위협 모델링 실습입니다."
article_tag1: Security
article_tag2: CVE
article_tag3: STRIDE
article_section: Security
meta_keywords: "STRIDE, ThreatModeling, TrustBoundary, Architecture, 보안 기초, CVE 연구, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:03:00 +0900'
permalink: /ko/2026/security/security-04-threat-modeling-trust-boundary/
---

> **CVE 연구 및 오픈소스 기여 — 1단계 웹 보안 기초, 4/6회차**
> 이 연재는 공개 취약점과 허가된 로컬 실습을 대상으로, 보안 문제를 분류하고 분석·검증·개선하는 능력을 기르기 위한 학습 자료입니다.

## 1. 위협 모델링은 왜 필요한가?

소스코드에 접근 제어 검사가 수백 개 있다면 모든 줄을 동일한 깊이로 읽는 것은 비효율적입니다. 먼저 무엇이 보호 대상인지, 어떤 데이터 흐름이 위험한지 정리하면 분석 대상을 좁힐 수 있습니다.

위협 모델링은 시스템의 구조와 보안 요구사항을 바탕으로 어떤 문제가 발생할 수 있는지 검토하고 통제를 설계하는 과정입니다. 모델은 취약점 존재를 증명하는 결과가 아니라 검증할 가설을 만드는 도구입니다.

## 2. 가상의 작업 실행 플랫폼

사용자가 브라우저에서 작업을 요청하고 API 서버가 작업 에이전트에 전달하는 플랫폼을 가정합니다.

~~~text
[Browser]
     |
     | 사용자 세션
===== 신뢰 경계 A =====
     |
[API Gateway] -----> [Database]
     |
     | 장비 인증
===== 신뢰 경계 B =====
     |
[Worker Agent] ----> [Execution Environment]
~~~

경계 A는 외부 클라이언트와 서버 사이, 경계 B는 사용자 요청을 처리하는 서버와 장비 에이전트 사이입니다. 두 경계의 인증 방식과 권한 수준은 서로 다를 수 있습니다.

| 자산 | 보호 정책 |
|---|---|
| 사용자 세션 | 허가된 사용자만 사용 |
| 작업 정의 | 승인된 사용자만 수정 |
| 에이전트 인증 정보 | 해당 서비스 간 통신에만 사용 |
| 작업 결과 | 권한이 있는 사용자만 조회 |
| 실행 자원 | 승인된 작업 범위에서 이용 |

## 3. STRIDE로 위협 분류

| 분류 | 의미 | 보호 특성 | 검토 질문 |
|---|---|---|---|
| Spoofing | 신원 위장 | 인증 | 장비나 사용자의 신원을 검증하는가? |
| Tampering | 데이터 변조 | 무결성 | 전송 중·저장 중 변경을 막는가? |
| Repudiation | 행위 부인 | 추적성 | 작업 주체와 결과를 감사할 수 있는가? |
| Information Disclosure | 정보 노출 | 기밀성 | 로그나 응답에 비밀이 나가는가? |
| Denial of Service | 서비스 거부 | 가용성 | 처리 시간과 동시 요청 수가 제한되는가? |
| Elevation of Privilege | 권한 상승 | 인가 | 사용자 권한이 장비 권한으로 과도하게 확대되는가? |

STRIDE는 문제의 분류를 돕지만 어떤 문제가 더 시급한지 자동으로 정해 주지는 않습니다.

## 4. 데이터 흐름 중심의 보안 검토

예를 들어 사용자가 작업 ID를 지정했을 때 시스템이 해야 하는 일이 다음과 같다면 검증 위치를 나눌 수 있습니다.

| 단계 | 입력 | 검증 | 결과 |
|---|---|---|---|
| Gateway | 사용자 인증 정보 | 유효성 및 만료 확인 | 주체 식별 |
| API | 작업 ID | 소유권·업무 권한 확인 | 허용 작업 |
| Relay | 전달 대상 | 등록된 장비 및 권한 범위 확인 | 전달 요청 |
| Worker | 서비스 인증 정보 | 발급 주체·대상 검증 | 제한된 실행 |
| Results | 작업 결과 | 결과 소유권 및 민감정보 필터 | 사용자 응답 |

핵심은 한 계층의 검증을 다른 계층이 보안 근거 없이 전제하지 않도록 하는 것입니다.

## 5. 우선순위를 정하는 방법

다음은 교육용 3단계 평가입니다. 실제 조직에서는 자산의 중요도와 환경에 맞춘 평가 기준을 정해야 합니다.

| 위협 후보 | 가능성 | 영향 | 검증 계획 |
|---|---|---|---|
| 작업 소유권 검사 누락 | 중 | 높음 | 타인 접근 거부 테스트 |
| 민감 토큰 로그 노출 | 중 | 높음 | 로깅 설정과 출력 검사 |
| 작업 요청 처리 지연 | 중 | 중 | 제한된 부하 테스트와 타임아웃 검증 |

검증 결과는 후보, 확인됨, 반증됨, 추가 정보 필요 상태로 구분합니다. 불확실성을 숨기지 않는 것이 좋은 보안 분석의 기본입니다.

## 6. 실습: 자신의 서비스로 위협 모델 작성

1. 사용자, 서버, 데이터베이스, 외부 서비스를 도식으로 표시합니다.
2. 각 화살표에 전달 데이터와 인증 방식을 적습니다.
3. 신뢰 수준이 바뀌는 경계를 표시합니다.
4. 각 경계마다 STRIDE 질문을 적용합니다.
5. 의심 지점의 실제 코드를 찾아 검증 테스트를 작성합니다.

이 과정을 거치면 막연하게 위험한 코드가 있는지 묻는 대신 구체적인 보안 정책과 테스트 조건을 제시할 수 있습니다.

## 참고 자료

- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP Web Security Testing Guide](https://wstg.owasp.org/)

## 1단계 연재 목차

- [[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험](/ko/2026/security/security-01-information-security-fundamentals/)
- [[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계](/ko/2026/security/security-02-http-web-security/)
- [[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어](/ko/2026/security/security-03-authentication-authorization/)
- **[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기 (현재 글)**
- [[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이](/ko/2026/security/security-05-encoding-hashing-encryption-signature/)
- [[CVE 연구 06] CVE, CWE, CVSS, OWASP — 취약점 평가와 오픈소스 기여 방법](/ko/2026/security/security-06-cve-cwe-cvss-owasp/)
