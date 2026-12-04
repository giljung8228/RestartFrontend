# RestartFrontend

## 프로젝트 정보
- React 19 + Vite, JavaScript
- 실행: `npm run dev` / 빌드: `npm run build` / 린트: `npm run lint`
- 백엔드 레포: Restart (Java / Spring)

## 작업 방식
- 작업 전 구현 방향을 설명하고, 승인받은 뒤 진행한다.
- 요청한 범위 안에서만 작업한다. 요청 없이 라이브러리를 추가하지 않는다.
- 기존 코드의 구조와 컨벤션을 유지한다.
- 승인 없이 커밋, Push, Merge하지 않는다.
- 커밋, 브랜치, PR 작업을 할 때는 `CONTRIBUTING.md`를 읽고 따른다.

## 응답 규칙 (토큰 절약)
- 코드 수정 시 파일 전체를 다시 출력하지 말고 변경된 부분만 보여준다.
- 묻지 않은 서론과 마무리 요약은 생략한다.
- 변경되지 않은 파일은 다시 읽지 않는다.
- `node_modules`, `dist`, `package-lock.json`은 필요할 때만 읽는다.
- 방법이 여러 개면 추천 1개와 이유 한 줄만 쓴다. 비교는 요청할 때만.

## 스킬 사용
- PR 생성 → `pr` (병합은 사용자가 직접)
- 코드 리뷰, 커밋 전 점검 → `code-review`
- 화면, 컴포넌트, 스타일 작업 → `human-ui`
- README, 문서 작성 → `human-writing`
- 인증, 토큰 저장, API 호출, 환경변수 관련 작업 → `secure-coding`

## 금지
- `.env` 파일을 읽거나 내용을 출력하지 않는다.
- `VITE_` 환경변수에 비밀 키를 넣지 않는다. 빌드 결과에 그대로 노출된다.
