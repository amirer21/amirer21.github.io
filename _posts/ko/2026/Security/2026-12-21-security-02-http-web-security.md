---
title: "[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계"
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
- HTTP
- Cookie
- ASGI
- WebSecurity
toc: true
toc_sticky: true
toc_label: 목차
description: "HTTP 요청이 서버로 전달되는 과정을 분석하고 URL, 헤더, 본문, 쿠키와 프록시의 보안 검증 지점을 이해합니다."
article_tag1: Security
article_tag2: CVE
article_tag3: HTTP
article_section: Security
meta_keywords: "HTTP, Cookie, ASGI, WebSecurity, 보안 기초, CVE 연구, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:01:00 +0900'
permalink: /ko/2026/security/security-02-http-web-security/
---

> **CVE 연구 및 오픈소스 기여 — 1단계 웹 보안 기초, 2/6회차**
> 이 연재는 공개 취약점과 허가된 로컬 실습을 대상으로, 보안 문제를 분류하고 분석·검증·개선하는 능력을 기르기 위한 학습 자료입니다.

## 1. HTTP를 보안 관점에서 읽기

HTTP는 클라이언트와 서버가 메시지를 교환하는 프로토콜입니다. 보안 분석에서는 메시지의 구성뿐 아니라 **각 값을 누가 제어하는가**가 중요합니다.

아래는 가상의 로컬 문서 서비스 요청입니다.

~~~http
POST /documents?format=json HTTP/1.1
Host: localhost:8000
Content-Type: application/json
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

## 4. Cookie와 브라우저 보안

쿠키는 브라우저가 저장하고 적용 범위에 맞게 요청에 첨부하는 데이터입니다. 쿠키 속성들은 각각 목적이 다릅니다.

| 속성 | 역할 | 한계 |
|---|---|---|
| Secure | 안전한 전송을 요구 | 서버 내부 암호화와는 별개 |
| HttpOnly | 자바스크립트에서 직접 읽기 제한 | XSS 요청 자체를 모두 막지는 않음 |
| SameSite | 사이트 간 요청에 쿠키가 첨부되는 조건 제한 | 모든 CSRF를 해결하지 않음 |
| Path / Domain | 쿠키 적용 범위 설정 | 서버 인가를 대체하지 못함 |

HTTPS는 전송 도중의 데이터 보호에 중요하지만 로그인 사용자에게 타인의 데이터 접근 권한을 주는 오류까지 해결하지 못합니다.

## 5. 로컬 실습: 요청 메타데이터 검증

다음 코드에서는 실제 네트워크 통신 대신 입력을 명시적으로 전달해 검증 흐름을 확인합니다.

~~~python
def validate_request(method, content_type, body_size):
    if method != "POST":
        return 405
    if content_type != "application/json":
        return 415
    if not 0 <= body_size <= 4096:
        return 413
    return 200

assert validate_request("POST", "application/json", 200) == 200
assert validate_request("GET", "application/json", 200) == 405
assert validate_request("POST", "text/plain", 200) == 415
assert validate_request("POST", "application/json", 4097) == 413
~~~

실제로는 Content-Type의 파라미터를 파싱하고 스트리밍 중 실제 바이트 수를 제한해야 합니다. 헤더에 적힌 Content-Length만 신뢰해서는 안 됩니다. 위 코드는 검증 순서의 학습용 예제입니다.

## 6. 코드 리뷰 체크리스트

- 요청 데이터의 실제 원본과 변경 가능한 범위를 파악했는가?
- 프록시와 애플리케이션의 제한 정책이 일관되는가?
- 인증 이전에 큰 입력을 처리할 필요가 있는가?
- 응답과 로그에 민감한 헤더 및 토큰이 포함되지 않는가?
- 클라이언트와 서버가 같은 경로를 해석하는가?

## 참고 자료

- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## 1단계 연재 목차

- [[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험](/ko/2026/security/security-01-information-security-fundamentals/)
- **[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계 (현재 글)**
- [[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어](/ko/2026/security/security-03-authentication-authorization/)
- [[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기](/ko/2026/security/security-04-threat-modeling-trust-boundary/)
- [[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이](/ko/2026/security/security-05-encoding-hashing-encryption-signature/)
- [[CVE 연구 06] CVE, CWE, CVSS, OWASP — 취약점 평가와 오픈소스 기여 방법](/ko/2026/security/security-06-cve-cwe-cvss-owasp/)
