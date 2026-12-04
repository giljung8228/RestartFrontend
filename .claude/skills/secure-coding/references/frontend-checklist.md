# 프론트엔드 보안 점검표

## 렌더링 (XSS)
- [ ] `dangerouslySetInnerHTML`, `innerHTML`, `v-html` 사용 금지. 꼭 필요하면 DOMPurify로 정화
- [ ] 사용자 입력으로 만든 URL은 `javascript:` 스킴 차단
- [ ] 외부 링크는 `rel="noopener noreferrer"`

## 토큰 / 인증
- [ ] 토큰 저장 위치를 결정하고 이유를 기록
  - HttpOnly 쿠키: XSS로 탈취하기 어려움. CSRF 대응 필요
  - localStorage: 구현이 쉬움. XSS에 취약
- [ ] 로그아웃 시 저장된 토큰과 사용자 정보 삭제
- [ ] 권한 체크는 프론트에서 화면만 숨기는 것으로 끝내지 않기 (서버에서 반드시 검사)

## 비밀 정보
- [ ] 프론트 코드나 `VITE_`, `NEXT_PUBLIC_` 환경변수에 비밀 키 넣지 않기 (빌드 결과에 그대로 노출됨)
- [ ] 외부 API 키가 필요한 호출은 백엔드를 거쳐서 처리

## 기타
- [ ] 운영 빌드에서 `console.log`로 토큰이나 응답 전체 출력 금지
- [ ] 소스맵을 운영 환경에 공개하지 않기
- [ ] `npm audit`로 의존성 취약점 확인
