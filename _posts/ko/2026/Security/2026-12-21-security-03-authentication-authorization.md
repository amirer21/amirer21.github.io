---
title: "[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어"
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
- Authentication
- Authorization
- JWT
- RBAC
toc: true
toc_sticky: true
toc_label: 목차
description: "Authentication과 Authorization의 차이를 구분하고 JWT, 세션, 역할 및 소유권 검증을 코드와 테스트로 학습합니다."
article_tag1: Security
article_tag2: CVE
article_tag3: Authentication
article_section: Security
meta_keywords: "Authentication, Authorization, JWT, RBAC, 보안 기초, CVE 연구, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:02:00 +0900'
permalink: /ko/2026/security/security-03-authentication-authorization/
---

> **CVE 연구 및 오픈소스 기여 — 1단계 웹 보안 기초, 3/6회차**
> 이 연재는 공개 취약점과 허가된 로컬 실습을 대상으로, 보안 문제를 분류하고 분석·검증·개선하는 능력을 기르기 위한 학습 자료입니다.

## 1. 로그인만 하면 안전한가?

인증(Authentication)은 요청 주체의 신원을 확인하는 과정입니다. 인가(Authorization)는 확인된 주체가 특정 행동을 수행할 수 있는지 결정하는 과정입니다.

| 구분 | 인증 | 인가 |
|---|---|---|
| 질문 | 누구인가? | 무엇을 해도 되는가? |
| 근거 | 세션, 인증 토큰 | 역할, 소유권, 정책 |
| 예시 | 사용자 10 확인 | 문서 7 수정 가능 여부 |

인증에 성공했다고 해서 모든 데이터에 대한 접근 권한이 부여되는 것은 아닙니다.

## 2. 세션과 JWT 비교

| 항목 | 서버 측 세션 | JWT 기반 액세스 토큰 |
|---|---|---|
| 대표적 구조 | 클라이언트는 식별자, 서버는 상태 보관 | 토큰에 클레임 포함 |
| 검증 | 세션 저장소 확인 | 서명 및 클레임 확인 |
| 만료/폐기 | 서버 상태 변경 | 만료·갱신·폐기 정책 필요 |
| 주의점 | 세션 고정, 탈취 | 서명 검증 누락, 과도한 유효기간 |

JWT는 기본적으로 데이터 표현 형식이지 자동으로 안전한 인증을 제공하는 기술은 아닙니다. 서명된 JWT의 페이로드는 암호화되지 않은 경우 읽을 수 있습니다. 검증 시 예상 알고리즘과 키를 강제하고, 사용 목적에 맞게 만료, 발급자, 대상 서비스 등의 클레임을 검사해야 합니다.

액세스 토큰을 로그에 남기거나 URL 쿼리로 전송하는 방식도 피합니다. 세션 또는 토큰이 탈취될 가능성을 고려해 재인증 및 폐기 정책을 함께 설계합니다.

## 3. RBAC와 객체 단위 인가

RBAC(Role-Based Access Control)는 역할을 바탕으로 권한을 부여합니다. 하지만 일반 사용자라는 역할만으로는 자신과 타인의 문서를 구분할 수 없습니다.

예를 들어 정책이 다음과 같다고 가정합니다.

- 관리자: 지정된 모든 문서 읽기 가능
- 일반 사용자: 자신이 소유한 문서만 읽기 가능
- 비로그인 사용자: 읽기 불가

## 4. 전체 실행 가능한 권한 검증 예제

다음은 인증 계층이 사용자 객체의 ID와 역할을 검증했다는 전제하에 인가만 구현한 예제입니다.

~~~python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    id: int
    role: str

@dataclass(frozen=True)
class Document:
    id: int
    owner_id: int

def can_read(user, document):
    if user is None:
        return False
    if user.role == "admin":
        return True
    return user.role == "member" and user.id == document.owner_id

doc = Document(7, 10)
assert can_read(User(10, "member"), doc)
assert not can_read(User(20, "member"), doc)
assert can_read(User(99, "admin"), doc)
assert not can_read(None, doc)
assert not can_read(User(10, "unknown"), doc)
print("authorization tests passed")
~~~

| 입력 | 인증 여부 | 정책 평가 | 결과 |
|---|---|---|---|
| 소유자 | 인증됨 | 소유권 일치 | 허용 |
| 타인 | 인증됨 | 소유권 불일치 | 거부 |
| 관리자 | 인증됨 | 정책상 관리자 권한 | 허용 |
| None | 미인증 | 주체 없음 | 거부 |
| 알 수 없는 역할 | 인증됨 | 허용 역할 아님 | 거부 |

사용자가 요청 본문에 role이나 user_id를 보내는 것만으로 서버가 해당 권한을 부여해서는 안 됩니다. 실제 서비스에서는 인증된 주체의 권한을 신뢰할 수 있는 서버 데이터에서 결정합니다.

## 5. 프레임워크 적용 관점

- Django: 사용자 인증 뒤 ORM 조회 범위를 소유자로 제한하거나 객체 단위 권한을 확인합니다.
- FastAPI: 인증 의존성과 리소스 권한 확인 의존성을 분리합니다.
- Starlette: 인증 미들웨어만으로 객체 권한이 자동 적용되지는 않으므로 엔드포인트에서 정책을 집행합니다.

보안 정책이 명확하면 어떤 프레임워크를 사용하더라도 테스트 기준을 공유할 수 있습니다.

## 6. 실습: 권한 매트릭스 작성

문서 API에 조회, 수정, 삭제 기능을 추가한다고 가정합니다. 소유자, 일반 타인, 관리자, 비로그인 사용자에 대해 각 작업의 허용 여부를 표로 작성하고 테스트를 설계합니다. 특히 읽기 권한이 있다고 해서 수정 권한까지 주어져야 하는지 구분합니다.

## 참고 자료

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [RFC 8725 JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)

## 1단계 연재 목차

- [[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험](/ko/2026/security/security-01-information-security-fundamentals/)
- [[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계](/ko/2026/security/security-02-http-web-security/)
- **[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어 (현재 글)**
- [[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기](/ko/2026/security/security-04-threat-modeling-trust-boundary/)
- [[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이](/ko/2026/security/security-05-encoding-hashing-encryption-signature/)
- [[CVE 연구 06] CVE, CWE, CVSS, OWASP — 취약점 평가와 오픈소스 기여 방법](/ko/2026/security/security-06-cve-cwe-cvss-owasp/)
