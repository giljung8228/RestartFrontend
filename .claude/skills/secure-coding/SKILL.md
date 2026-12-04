---
name: secure-coding
description: 인증/인가, API, 입력 처리, DB 쿼리, 파일 업로드, 설정 파일, Docker, 의존성을 작성하거나 리뷰할 때 사용. OWASP Top 10 기준으로 Spring 백엔드와 웹 프론트엔드의 보안 문제를 점검한다.
---

# Secure Coding

## 항상 지킬 것
- 비밀 정보(API 키, DB 비밀번호, JWT 시크릿)는 코드에 쓰지 않고 환경변수 이름으로만 참조한다.
- `.env`와 시크릿 설정 파일은 읽거나 출력하지 않는다.
- 로그와 에러 응답에 비밀번호, 토큰, 개인정보, 스택트레이스를 노출하지 않는다.

## 작업별 점검
- 백엔드 코드(Controller, Service, Repository, Security 설정, Docker) → `references/backend-checklist.md`
- 프론트 코드(토큰 저장, API 호출, 렌더링) → `references/frontend-checklist.md`

## 보고 방식
문제를 발견하면 아래 형식으로 짧게 보고한다. 문제가 없으면 "보안 점검 통과" 한 줄만 쓴다.

```
[위험도: 높음/중간/낮음] 위치 — 문제 — 수정 방법
```
