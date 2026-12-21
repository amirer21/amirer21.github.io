---
title: "[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험"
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
- CIA
- Risk
- Vulnerability
- Backend
toc: true
toc_sticky: true
toc_label: 목차
description: "백엔드 개발자가 보안 취약점을 판단하기 위한 CIA, 자산, 위협, 약점, 위험의 관계와 코드 리뷰 사고법을 정리합니다."
article_tag1: Security
article_tag2: CVE
article_tag3: CIA
article_section: Security
meta_keywords: "CIA, Risk, Vulnerability, Backend, 보안 기초, CVE 연구, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:00:00 +0900'
permalink: /ko/2026/security/security-01-information-security-fundamentals/
---

> **CVE 연구 및 오픈소스 기여 — 1단계 웹 보안 기초, 1/6회차**
> 이 연재는 공개 취약점과 허가된 로컬 실습을 대상으로, 보안 문제를 분류하고 분석·검증·개선하는 능력을 기르기 위한 학습 자료입니다.

## 1. 기능 개발과 보안 개발의 차이

기능 개발은 정상 요구사항을 만족하는지 확인합니다. 보안 개발은 허용하지 않은 행동까지 시스템에서 차단되는지 확인합니다. 예를 들어 주문 조회 기능이 정상적으로 응답하는 것만으로는 충분하지 않습니다. 현재 사용자가 해당 주문을 볼 권한도 있는지 검증해야 합니다.

보안 문제를 찾는 출발점은 공격 기법 암기가 아니라 **보안 정책을 먼저 정의하는 일**입니다.

## 2. 정보보안의 세 가지 목표: CIA Triad

| 요소 | 의미 | 위반 사례 | 개발 관점 |
|---|---|---|---|
| Confidentiality(기밀성) | 허가된 주체만 정보를 열람 | 타인의 배송지 노출 | 접근 제어, 데이터 암호화 |
| Integrity(무결성) | 허가 없는 변경을 방지 | 다른 사람의 주문 상태 변경 | 권한 검증, 데이터 검증 |
| Availability(가용성) | 필요한 때 서비스를 이용 | 자원 고갈로 요청 처리 중단 | 제한값, 타임아웃, 복구 |

세 요소는 서로 배타적이지 않습니다. 인증 토큰 노출은 기밀성 침해이며 이후 다른 사람의 권한으로 데이터가 변경될 가능성도 있습니다.

## 3. 자산에서 위험까지

| 개념 | 판단 질문 | 주문 시스템 예시 |
|---|---|---|
| Asset(자산) | 무엇을 보호하는가? | 주문과 배송지 |
| Threat(위협) | 어떤 일이 일어날 수 있는가? | 무단 조회 |
| Weakness(약점) | 어떤 설계나 구현이 부족한가? | 소유자 확인 누락 |
| Vulnerability(취약점) | 실제 보안 정책 위반이 가능한가? | 로그인한 타인에게 주문 노출 |
| Impact(영향) | 무엇을 잃는가? | 개인정보 기밀성 |
| Control(통제) | 어떻게 차단하는가? | 서버 측 소유권 검증 |
| Risk(위험) | 발생 가능성과 영향은 어느 정도인가? | 공개 API와 실제 고객 데이터 여부 |

위험은 발생 가능성과 영향을 함께 고려합니다. 단순히 두 값을 곱하는 모델은 비교에 유용하지만 실제 위험 평가 공식은 아닙니다. 테스트 데이터와 운영 개인정보의 위험 수준이 다른 이유가 여기에 있습니다.

## 4. 코드로 판단하기

다음은 외부 연결이 없는 파이썬 예제입니다. 로그인한 사용자 ID는 신뢰할 수 있는 인증 계층에서 전달되었다고 가정합니다.

~~~python
orders = {1: {"owner": 10, "amount": 30000}}

def get_order(user_id, order_id):
    order = orders.get(order_id)
    if order is None or order["owner"] != user_id:
        return None
    return {"amount": order["amount"]}

assert get_order(10, 1) == {"amount": 30000}
assert get_order(20, 1) is None
assert get_order(10, 999) is None
print("security policy tests passed")
~~~

| 단계 | 현재 상태 | 조건 평가 | 결과 |
|---|---|---|---|
| 1 | 사용자 10, 주문 1 | 소유자 일치 | 금액 반환 |
| 2 | 사용자 20, 주문 1 | 소유자 불일치 | 접근 거부 |
| 3 | 사용자 10, 주문 999 | 주문 없음 | 접근 거부 |

중요한 점은 테스트에서 반환값뿐 아니라 **누가 무엇에 접근할 수 있는가**를 확인했다는 것입니다. 실제 서비스에서는 인증 계층, DB 조회 조건, 예외 처리와 HTTP 응답을 함께 설계해야 합니다.

## 5. 실습: 보안 정책을 먼저 써 보기

1. 자신의 서비스에서 보호해야 할 자산 세 가지를 선정합니다.
2. 각 자산에 대한 읽기·쓰기·삭제 권한 정책을 문장으로 작성합니다.
3. 해당 정책을 검증하는 코드를 찾아 호출 흐름을 기록합니다.
4. 정상 사용자, 권한 없는 사용자, 없는 자원에 대한 테스트를 설계합니다.

일반적인 오류를 발견했더라도 보안 위반이나 영향이 입증되기 전에는 취약점 후보로 기록하는 것이 정확합니다.

## 6. 핵심 정리

- CIA는 피해를 분류하기 위한 기준입니다.
- 약점은 원인이 될 수 있는 조건이고, 취약점은 특정 제품에서 실제 보안 정책 위반을 일으킬 수 있는 결함입니다.
- 정상 동작 여부와 허용 범위 위반 여부는 별도로 검증합니다.

## 참고 자료

- [NIST CSRC Glossary](https://csrc.nist.gov/glossary)
- [MITRE CWE FAQ](https://cwe.mitre.org/about/faq.html)
- [OWASP Web Security Testing Guide](https://wstg.owasp.org/)

## 1단계 연재 목차

- **[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험 (현재 글)**
- [[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계](/ko/2026/security/security-02-http-web-security/)
- [[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어](/ko/2026/security/security-03-authentication-authorization/)
- [[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기](/ko/2026/security/security-04-threat-modeling-trust-boundary/)
- [[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이](/ko/2026/security/security-05-encoding-hashing-encryption-signature/)
- [[CVE 연구 06] CVE, CWE, CVSS, OWASP — 취약점 평가와 오픈소스 기여 방법](/ko/2026/security/security-06-cve-cwe-cvss-owasp/)
