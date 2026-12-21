---
title: "[웹 보안 기초 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계"
author_profile: true
read_time: true
comments: true
share: true
related: true
categories:
- Security
tags:
- Security
- HTTP
- Cookie
- ASGI
- WebSecurity
toc: true
toc_sticky: true
toc_label: 목차
description: "HTTP 요청이 서버로 전달되는 과정을 분석하고 URL, 헤더, 본문, 쿠키와 프록시의 보안 검증 지점을 이해합니다."
article_tag1: Security
article_tag2: WebSecurity
article_tag3: HTTP
article_section: Security
meta_keywords: "HTTP, Cookie, ASGI, WebSecurity, 보안 기초, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:01:00 +0900'
permalink: /ko/2026/security/security-02-http-web-security/
---

> **백엔드 개발자를 위한 웹 보안 기초 — 2/5회차**
> 이 연재는 백엔드 개발자가 웹 보안의 기본 원리를 이해하고, 안전한 시스템을 설계·개발·테스트하는 능력을 기르기 위한 학습 자료입니다.

## 1. HTTP를 보안 관점에서 읽기

HTTP는 클라이언트와 서버가 메시지를 교환하는 프로토콜입니다. 보안 분석에서는 메시지의 구성뿐 아니라 **각 값을 누가 제어하는가**가 중요합니다.

### 택배 요청에 비유하는 HTTP

HTTP 요청을 택배 접수에 비유하면 메서드는 "조회/접수/변경"과 같은 업무 종류, 주소는 대상, 헤더는 송장에 붙은 부가 정보, 본문은 실제 내용물입니다. 서버는 받는 사람이 적혀 있다는 이유만으로 발송자의 신원이나 내용물의 안전성을 확정하지 않습니다.

HTTP는 기본적으로 요청 자체가 의미를 갖는 무상태(stateless) 프로토콜입니다. 이전 요청의 로그인 상태를 이어 가려면 쿠키와 세션 또는 인증 토큰 같은 애플리케이션 메커니즘이 필요합니다. TCP 연결을 유지하는 것과 사용자 로그인 상태를 유지하는 것은 서로 다른 문제입니다.

### URL은 어떻게 구성될까요?

~~~text
https://example.test:8443/documents/7?format=json#preview
  │         │        │       │           │         └─ Fragment
  │         │        │       │           └─ Query
  │         │        │       └─ Path
  │         │        └─ Port
  │         └─ Host
  └─ Scheme
~~~

브라우저에서 일반 HTTP 요청을 만들 때 fragment는 서버에 보내지 않습니다. Path와 Query는 서버의 기능 및 입력을 선택하고, 스킴은 통신 방식과 관계가 있습니다. 예제 도메인은 설명용입니다. URL 쿼리에는 민감한 인증 정보나 개인정보를 넣지 않는 것이 좋습니다. 브라우저 기록, 서버 로그 등의 기록 범위가 넓을 수 있기 때문입니다.

### HTTP 메서드: 업무 의도와 실제 동작

| 메서드 | 일반적 의미 | 안전(Safe) | 멱등(Idempotent) |
|---|---|---|---|
| GET | 조회 | 예 | 예 |
| HEAD | GET과 같은 메타데이터 조회 | 예 | 예 |
| POST | 생성·처리 요청 등 | 아니오 | 보장하지 않음 |
| PUT | 대상 표현 교체 | 아니오 | 예 |
| PATCH | 부분 수정 | 아니오 | 보장하지 않음 |
| DELETE | 삭제 요청 | 아니오 | 예 |

안전하다는 말은 메서드의 정의상 서버 상태 변경 요청을 의미하지 않는다는 뜻이지 보안 공격에 안전하다는 뜻은 아닙니다. 멱등성은 동일한 요청을 여러 번 수행해도 서버에 의도된 효과가 같다는 성질입니다. 항상 응답이 같아야 한다는 뜻이 아닙니다. GET의 업무 구현에서 데이터를 삭제하는 방식은 이 의미와 충돌하고 브라우저나 캐시의 동작에 따른 예기치 않은 문제가 생길 수 있습니다.


아래는 가상의 로컬 문서 서비스 요청입니다.

~~~http
POST /documents?format=json HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Content-Length: 25
Cookie: sessionid=example-only

{"title":"learning-note"}
~~~

| 구성 | 의미 | 보안 검증 |
|---|---|---|
| Method | 수행할 행동 | 접근 제어, 허용 메서드 |
| Path / Query | 대상 및 옵션 | 경로 정규화, 권한, 범위 |
| Host | 요청 대상 호스트 | 신뢰 가능한 호스트 |
| Cookie | 브라우저가 보낸 상태 정보 | 세션 유효성 |
| Body | 입력 데이터 | 타입, 길이, 규칙 |
| Content-Type | 데이터 형식 | 허용 형식과 파서 선택 |

클라이언트가 보낸 값의 형식이 정상이라고 해서 내용까지 신뢰할 수 있는 것은 아닙니다. 숫자로 파싱된 문서 ID도 권한 검증이 필요합니다.

### 서버가 받는 실제 메시지

HTTP/1.1 메시지는 요청 시작줄, 헤더, 빈 줄, 선택적인 본문으로 구성됩니다. HTTP/2와 HTTP/3의 전송 프레이밍은 다르지만 메서드, 상태 코드 등의 의미는 이어집니다. 다음은 위 요청에 대한 예시 응답입니다.

~~~http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 8
Cache-Control: no-store

{"id":7}
~~~

상태줄은 처리 결과, Content-Type은 표현 형식, Cache-Control은 캐시 동작에 대한 지시입니다. 본문은 응답 데이터입니다. 클라이언트의 Content-Type은 본문의 형식이고, Accept는 받을 표현 형식에 대한 선호를 표현합니다. 이름이 비슷하더라도 요청과 응답의 역할을 구분해야 합니다.

| 입력 위치 | 사용 예 | 서버 판단 |
|---|---|---|
| Path parameter | /documents/7 | 대상 ID |
| Query parameter | ?page=2 | 검색·페이지 옵션 |
| Header | Authorization | 인증 근거의 유효성 |
| Body | JSON의 title | 값과 업무 규칙 |
| Cookie | 세션 식별자 | 연결된 세션 상태 |

자료형 검증은 값이 기대하는 형태인지 확인하는 절차이고, 의미 검증은 업무상 허용되는 값인지 확인하는 절차입니다. 예를 들어 주문 수량이 정수라는 것과 주문 가능한 범위에 속한다는 것은 별개입니다.

### 레이어별 책임을 나누는 이유

| 계층 | 입력 | 주로 담당하는 검증 |
|---|---|---|
| Reverse Proxy | 연결과 HTTP 메시지 | TLS 종단, 연결·요청 크기·시간 정책 |
| ASGI Server | HTTP 메시지 | 프로토콜 파싱 및 애플리케이션 전달 |
| Middleware | 애플리케이션 요청 | 공통 인증·보안 헤더·공통 제어 |
| Router | 메서드와 경로 | 엔드포인트 선택 |
| Endpoint/Service | 파싱된 입력과 주체 | 객체 권한과 업무 규칙 |
| DB | 쿼리 | 제약 조건과 트랜잭션 |

이 표는 일반적인 구조 예시이며 정확한 미들웨어 실행 순서나 파싱 시점은 프레임워크 및 설정에 따라 달라집니다. API에서 역할이 확인됐더라도 서비스가 조회 대상 소유권을 검사해야 하는 이유가 여기에 있습니다.


## 2. 요청에서 응답까지

~~~text
Browser
  -> TLS / Reverse Proxy
  -> ASGI Server
  -> Middleware
  -> Router
  -> Endpoint
  -> Database
  <- Response
~~~

유효하지 않은 요청은 가능한 한 적절한 계층에서 거부합니다. 프록시는 전체 요청 크기나 시간 제한을 다루고, 애플리케이션은 업무 규칙을 검증합니다. 특히 전달 헤더는 신뢰되는 프록시가 관리하는 경우에만 원본 요청에 관한 근거로 사용할 수 있습니다.

## 3. HTTP 상태 코드와 보안

| 상태 | 의미 | 예시 |
|---|---|---|
| 200 | 요청 성공 | 허용된 자료 조회 |
| 400 | 잘못된 요청 | 유효하지 않은 입력 |
| 401 | 유효한 인증이 필요함 | 인증 토큰 부재 |
| 403 | 서버가 요청 이행을 거부함 | 권한 부족 |
| 404 | 리소스 없음 또는 존재 비공개 | 타인의 문서 접근을 숨김 |
| 413 | 요청 본문이 너무 큼 | 크기 제한 초과 |

응답 코드만 바꾼다고 보안이 강화되는 것은 아닙니다. 실제 조회와 변경 작업이 일어나기 전에 권한을 검사해야 합니다. 401 응답의 인증 체계와 403/404 선택은 API 정책에 맞추어 일관되게 처리합니다.

### 401과 403을 예로 구분하기

도서관 출입증이 없거나 유효하지 않다면 본인을 확인할 수 없는 상태입니다. 출입증은 있지만 직원 전용 공간에 들어갈 수 없다면 권한 부족 상태입니다. HTTP에서는 각각 401과 403에 대응하는 상황으로 이해할 수 있습니다. 인증이 필요한 401 응답에는 관련 인증 방식에 맞는 WWW-Authenticate 헤더가 필요합니다.

유효한 문서 번호인지 외부에 알려 주지 않기 위해 권한 없는 자원에도 404를 반환하는 정책을 채택할 수 있습니다. 하지만 단순히 응답 문자만 통일하는 것보다 실제 접근 거부, 오류 응답의 정보 최소화, 일관된 정책이 더 중요합니다.


## 4. Cookie와 브라우저 보안

쿠키는 브라우저가 저장하고 적용 범위에 맞게 요청에 첨부하는 데이터입니다. 쿠키 속성들은 각각 목적이 다릅니다.

| 속성 | 역할 | 한계 |
|---|---|---|
| Secure | 안전한 전송을 요구 | 서버 내부 암호화와는 별개 |
| HttpOnly | 자바스크립트에서 직접 읽기 제한 | XSS 요청 자체를 모두 막지는 않음 |
| SameSite | 사이트 간 요청에 쿠키가 첨부되는 조건 제한 | 모든 CSRF를 해결하지 않음 |
| Path / Domain | 쿠키 적용 범위 설정 | 서버 인가를 대체하지 못함 |

HTTPS는 전송 도중의 데이터 보호에 중요하지만 로그인 사용자에게 타인의 데이터 접근 권한을 주는 오류까지 해결하지 못합니다.

### Cookie, 세션과 브라우저의 연결

~~~text
1. 로그인 요청
2. 서버가 인증 정보 확인
3. 응답 Set-Cookie: 세션 식별자
4. 브라우저가 쿠키 저장
5. 이후 적용 범위에 맞는 요청에 Cookie 첨부
6. 서버가 세션 상태를 조회하고 인증·인가 수행
~~~

Set-Cookie는 서버가 브라우저에 쿠키 저장을 요청하는 응답 헤더이고, Cookie는 브라우저 등이 서버에 전달하는 요청 헤더입니다. 쿠키 자체가 암호화 또는 인증을 보장하지는 않습니다. 서버가 쿠키의 의미에 맞는 유효성 검사를 수행해야 합니다.

### Origin, Site, CORS, CSRF의 차이

Origin은 스킴, 호스트, 포트의 조합입니다. Site는 브라우저 정책에서 등록 가능한 도메인과 스킴 등을 기준으로 구분하는 별도의 개념입니다. 따라서 같은 사이트라도 origin이 다를 수 있습니다.

CORS는 브라우저가 다른 origin의 응답을 스크립트에 공유하도록 허용하는 방식입니다. API의 로그인이나 권한 검사를 대체하지 못합니다. CSRF는 사용자가 로그인한 상태에서 브라우저가 인증 쿠키를 자동 첨부하는 특성이 문제와 연결될 수 있으므로 상태 변경 요청에 CSRF 토큰 등 적절한 보호를 적용해야 합니다. HttpOnly는 스크립트가 쿠키 값을 직접 읽는 것을 제한하지만, 이미 실행된 악성 스크립트의 모든 동작을 막는 수단은 아닙니다.


## 5. 로컬 실습: 요청 메타데이터 검증

다음 코드에서는 실제 네트워크 통신 대신 입력을 명시적으로 전달해 검증 흐름을 확인합니다.

~~~python
def validate_request(method, content_type, body_size):
    if method != "POST":
        return 405
    if content_type != "application/json":
        return 415
    if body_size < 0:
        return 400
    if body_size > 4096:
        return 413
    return 200

assert validate_request("POST", "application/json", 200) == 200
assert validate_request("GET", "application/json", 200) == 405
assert validate_request("POST", "text/plain", 200) == 415
assert validate_request("POST", "application/json", 4096) == 200
assert validate_request("POST", "application/json", 4097) == 413
assert validate_request("POST", "application/json", -1) == 400
~~~

실제로는 Content-Type의 파라미터를 파싱하고 스트리밍 중 실제 바이트 수를 제한해야 합니다. 헤더에 적힌 Content-Length만 신뢰해서는 안 됩니다. 위 코드는 검증 순서의 학습용 예제입니다.

### 입력 제한을 정하는 이유

4,096바이트 제한이 있다고 해서 반드시 안전한 것은 아닙니다. 어떤 파서를 거치는지, 결과 데이터가 얼마나 커지는지, 요청 몇 개를 동시에 처리하는지 고려해야 합니다. CPU, 메모리, DB 연결 수 등의 비용을 제한하는 정책이 함께 필요합니다.

| 테스트 | 입력 | 기대 결과 |
|---|---|---|
| 정상 | POST, JSON, 200바이트 | 허용 |
| 경계 안 | POST, JSON, 4096바이트 | 허용 |
| 경계 밖 | POST, JSON, 4097바이트 | 413 |
| 지원하지 않는 형식 | POST, text/plain | 415 |
| 허용하지 않는 동작 | GET | 405 |

실제 서비스에서는 메서드 오류 응답의 Allow 헤더, Content-Type 파싱, 수신 바이트 제한을 서버 및 애플리케이션 설정과 함께 검토합니다. 본 실습은 네트워크 연결 없이 제한 기준을 이해하기 위한 함수입니다.

### 실무에서 자주 발생하는 오해

- HTTPS를 사용한다고 객체 권한이 자동으로 확인되는 것은 아닙니다.
- 요청에 사용자 ID가 포함되어 있다고 인증된 사용자의 ID라고 믿어서는 안 됩니다.
- CORS로 특정 origin만 허용해도 서버 인가 정책을 별도로 구현해야 합니다.
- Content-Length의 표시 값은 실제 수신량 제한을 대체할 수 없습니다.


## 6. 코드 리뷰 체크리스트

- 요청 데이터의 실제 원본과 변경 가능한 범위를 파악했는가?
- 프록시와 애플리케이션의 제한 정책이 일관되는가?
- 인증 이전에 큰 입력을 처리할 필요가 있는가?
- 응답과 로그에 민감한 헤더 및 토큰이 포함되지 않는가?
- 클라이언트와 서버가 같은 경로를 해석하는가?

## 참고 자료

- [MDN HTTP 메시지](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## 웹 보안 기초 연재 목차

- [[웹 보안 기초 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험](/ko/2026/security/security-01-information-security-fundamentals/)
- **[웹 보안 기초 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계 (현재 글)**
- [[웹 보안 기초 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어](/ko/2026/security/security-03-authentication-authorization/)
- [[웹 보안 기초 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기](/ko/2026/security/security-04-threat-modeling-trust-boundary/)
- [[웹 보안 기초 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이](/ko/2026/security/security-05-encoding-hashing-encryption-signature/)
