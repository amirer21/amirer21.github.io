---
title: "[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이"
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
- Cryptography
- Hashing
- TLS
- PasswordStorage
toc: true
toc_sticky: true
toc_label: 목차
description: "인코딩, 해시, 암호화, MAC, 전자서명과 TLS의 역할을 비교하고 Python으로 무결성 검증을 학습합니다."
article_tag1: Security
article_tag2: CVE
article_tag3: Cryptography
article_section: Security
meta_keywords: "Cryptography, Hashing, TLS, PasswordStorage, 보안 기초, CVE 연구, 백엔드 보안"
last_modified_at: '2026-12-21 12:00:00 +0900'
date: '2026-12-21 12:04:00 +0900'
permalink: /ko/2026/security/security-05-encoding-hashing-encryption-signature/
---

> **CVE 연구 및 오픈소스 기여 — 1단계 웹 보안 기초, 5/6회차**
> 이 연재는 공개 취약점과 허가된 로컬 실습을 대상으로, 보안 문제를 분류하고 분석·검증·개선하는 능력을 기르기 위한 학습 자료입니다.

## 1. 왜 서로 다른 개념을 구분해야 하는가?

개발 중 자주 보이는 오해는 Base64로 처리된 문자열은 비밀이며, 해시만 하면 비밀번호를 안전하게 저장했고, HTTPS면 서버 인가도 안전하다는 생각입니다. 각각의 기술은 서로 다른 문제를 해결합니다.

| 개념 | 목적 | 원문 복원 | 비밀 키 | 활용 |
|---|---|---|---|---|
| Encoding | 표현 형식 변환 | 가능 | 없음 | Base64, URL 인코딩 |
| Hashing | 고정 길이 요약 | 일반적으로 역변환 불가 | 보통 없음 | 파일 체크섬 |
| Encryption | 비밀성 보호 | 키로 가능 | 필요 | 저장 데이터 보호 |
| MAC | 공유 키 기반 인증·무결성 | 해당 없음 | 필요 | HMAC 메시지 검증 |
| Digital Signature | 공개키 기반 서명 검증 | 해당 없음 | 서명용 개인키 | 배포 파일 서명 |

해시의 역변환이 어렵다는 특성은 짧거나 예측 가능한 원문에 대한 추측 검증을 막는다는 뜻이 아닙니다.

## 2. 인코딩과 해시 실습

다음 예제는 Python 표준 라이브러리로 실행할 수 있습니다.

~~~python
import base64
import hashlib

message = b"security-learning"
encoded = base64.b64encode(message)
digest = hashlib.sha256(message).hexdigest()

assert base64.b64decode(encoded) == message
assert digest != hashlib.sha256(b"changed").hexdigest()

print(encoded.decode())
print(digest)
~~~

Base64는 누구든 원문으로 복원할 수 있습니다. SHA-256 해시는 데이터 변경 탐지에 활용할 수 있지만, 공격자가 새로운 데이터와 해시 값을 함께 변경할 수 있는 환경이라면 해시만으로 보내는 주체의 신뢰를 확인할 수 없습니다.

## 3. 비밀번호 저장과 일반 해시의 차이

비밀번호는 원문으로 저장하지 않으며 일반적인 빠른 해시 함수만 적용하는 것도 적절하지 않습니다. 비밀번호 저장 목적의 느린 알고리즘인 Argon2id 등과 고유 salt를 사용합니다. 널리 검토된 구현체 또는 프레임워크의 비밀번호 저장 기능을 사용하고, 비용 파라미터와 저장 형식은 배포 환경에 맞추어 관리합니다.

- Salt: 사용자별 고유한 무작위 값으로 동일 비밀번호가 동일 결과를 만드는 것을 방지합니다.
- Work factor: 비밀번호 한 번을 검증하는 데 드는 계산 비용을 설정합니다.
- Pepper: 선택적으로 별도 관리하는 비밀 값으로, 암호화 키 관리 정책이 필요합니다.

OWASP Password Storage Cheat Sheet를 기준으로 알고리즘과 설정을 검토합니다.

## 4. HMAC으로 메시지 무결성과 인증 확인하기

공유 비밀 키를 가진 두 시스템을 가정합니다. 다음 예제는 한 프로세스에서만 실행하며 임시 키를 생성합니다.

~~~python
import hmac
import secrets

key = secrets.token_bytes(32)
message = b"job-status:completed"

def create_tag(data):
    return hmac.digest(key, data, "sha256")

def verify(data, supplied_tag):
    expected = create_tag(data)
    return hmac.compare_digest(expected, supplied_tag)

tag = create_tag(message)
assert verify(message, tag)
assert not verify(b"job-status:failed", tag)
~~~

| 단계 | 처리 | 의미 |
|---|---|---|
| 생성 | 공유 키와 메시지로 MAC 계산 | 검증용 태그 생성 |
| 전달 | 메시지 및 태그 전송 | 메시지는 암호화되지 않음 |
| 검증 | 수신 메시지에서 MAC 재계산 | 변경 여부 확인 |
| 비교 | 일정 시간 비교 함수 사용 | 비교 과정의 타이밍 누출 완화 |

HMAC은 메시지가 언제 만들어졌는지 보장하지 않습니다. 동일 메시지의 재사용을 막아야 한다면 nonce, 시간 정보, 만료 및 재사용 방지 상태 같은 별도의 설계가 필요합니다.

## 5. TLS는 무엇을 보호하는가?

HTTPS는 HTTP를 TLS로 전송하는 방식입니다. 올바른 인증서 검증과 설정을 전제로 전송 중 정보 노출 및 변조를 방지하고 서버의 신원을 확인하는 데 도움이 됩니다. 그러나 서버 자체가 잘못된 권한 정책을 쓰거나 민감 데이터를 로그로 남긴다면 TLS가 이를 해결하지는 못합니다.

암호 기술을 선택할 때는 사용 목적을 먼저 명확히 합니다. 직접 알고리즘을 설계하지 않고 검토된 라이브러리의 안전한 인터페이스를 이용합니다.

## 6. 실습 질문

- 비밀번호를 복원할 필요가 있는가, 확인만 하면 되는가?
- 서명된 데이터가 기밀성도 갖는가?
- 공유 키를 가진 두 시스템 사이에서 키가 노출되면 어떤 영향을 받는가?
- 전송 보호와 저장 보호는 각각 어디에 적용해야 하는가?

## 참고 자료

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [Python hmac](https://docs.python.org/3/library/hmac.html)

## 1단계 연재 목차

- [[CVE 연구 01] 정보보안의 기본 원리 — CIA, 취약점, 위협과 위험](/ko/2026/security/security-01-information-security-fundamentals/)
- [[CVE 연구 02] HTTP와 웹 보안 — 요청·응답, 헤더, 쿠키, 신뢰 경계](/ko/2026/security/security-02-http-web-security/)
- [[CVE 연구 03] 인증과 인가 — JWT, 세션, RBAC와 객체 접근 제어](/ko/2026/security/security-03-authentication-authorization/)
- [[CVE 연구 04] 신뢰 경계와 위협 모델링 — STRIDE로 백엔드 설계 검토하기](/ko/2026/security/security-04-threat-modeling-trust-boundary/)
- **[CVE 연구 05] 인코딩과 암호화 — Hash, Encryption, Signature, TLS의 차이 (현재 글)**
- [[CVE 연구 06] CVE, CWE, CVSS, OWASP — 취약점 평가와 오픈소스 기여 방법](/ko/2026/security/security-06-cve-cwe-cvss-owasp/)
