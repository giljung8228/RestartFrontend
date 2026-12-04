# 백엔드 보안 점검표 (Spring)

## 인증 / 인가
- [ ] 비밀번호는 `BCryptPasswordEncoder`로 해싱
- [ ] JWT 액세스 토큰 만료 시간을 짧게 설정 (예: 30분 이하)
- [ ] Refresh Token은 Redis에 저장하고 로그아웃이나 재발급 시 무효화
- [ ] 리소스 접근 시 소유자 확인 (다른 사용자 ID로 조회, 수정 불가 = IDOR 방지)
- [ ] `permitAll()` 경로가 꼭 필요한 것만 열려 있는지 확인
- [ ] 관리자 API는 역할(Role) 검사

## 입력값 / DB
- [ ] 요청 DTO에 `@Valid`와 제약 어노테이션 적용
- [ ] 문자열을 이어 붙인 JPQL, Native Query 금지. 파라미터 바인딩 사용
- [ ] Entity를 요청이나 응답에 직접 쓰지 않고 DTO 사용 (Mass Assignment 방지)
- [ ] 페이지 크기(size)에 상한 설정
- [ ] 파일 업로드: 확장자 화이트리스트, 크기 제한, 저장 파일명은 UUID로, 실행 경로 밖에 저장

## 응답 / 에러
- [ ] `@RestControllerAdvice`로 공통 에러 응답. 스택트레이스나 SQL 오류 노출 금지
- [ ] 로그인 실패 메시지는 "아이디 또는 비밀번호가 틀렸습니다"로 통일 (계정 존재 여부 노출 금지)
- [ ] 로그인, 인증번호 API에 요청 횟수 제한 (Redis 활용)

## 통신
- [ ] CORS `allowedOrigins`에 `*` 금지. 실제 프론트 도메인만 허용
- [ ] 쿠키 사용 시 `HttpOnly`, `Secure`, `SameSite` 설정
- [ ] 운영 환경은 HTTPS

## 설정 / 비밀 정보
- [ ] `application.yml`에는 `${DB_PASSWORD}` 같은 환경변수 참조만
- [ ] `.gitignore`에 `.env`, `application-secret.yml`, `*.pem`, `*.key` 등록
- [ ] 운영 환경에서 Swagger, Actuator 상세 엔드포인트 비활성화 또는 인증 적용
- [ ] `spring.jpa.show-sql`, 디버그 로그는 운영 환경에서 끄기

## Docker / 인프라
- [ ] 컨테이너를 root가 아닌 사용자로 실행 (`USER` 지정)
- [ ] MySQL, Redis 포트를 외부에 노출하지 않기 (docker-compose 내부 네트워크 사용)
- [ ] Redis 비밀번호 설정
- [ ] 이미지에 `.env`나 키 파일이 포함되지 않도록 `.dockerignore` 작성

## 의존성 / 커밋
- [ ] GitHub Dependabot 활성화
- [ ] 커밋 전 gitleaks로 비밀 정보 검사
- [ ] 키가 GitHub에 한 번이라도 올라갔다면 커밋 삭제와 별개로 키를 즉시 재발급
