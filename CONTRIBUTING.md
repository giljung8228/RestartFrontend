# Contributing

## 1. Code Convention

- 컴포넌트는 PascalCase로 작성한다. (`LoginForm.jsx`)
- 함수와 변수는 camelCase로 작성하고, 커스텀 훅은 `use`로 시작한다. (`useAuth`)
- 하나의 파일에는 하나의 컴포넌트를 둔다.
- 이름은 짧고 명확하게 작성한다.
- 컴포넌트나 파일 이름에서 표현한 의미를 반복하지 않는다.
- 의미 없는 축약어를 사용하지 않는다.
- 하나의 함수와 컴포넌트는 하나의 책임을 가진다.
- 불필요한 주석과 중복 코드를 지양한다.
- 필요한 만큼만 설계하고 추상화한다.
- ESLint 경고를 남기지 않는다. (`npm run lint`)

## 2. Commit Convention

- 기능 및 작업 단위로 커밋한다.
- 변경 내용을 짧고 명확하게 작성한다.
- 관련 없는 작업을 하나의 커밋에 포함하지 않는다.

### Format

type: 작업 내용

### Type

| Type | Description |
|---|---|
| feat | 기능 추가 |
| fix | 버그 수정 |
| refactor | 코드 구조 개선 |
| test | 테스트 추가 및 수정 |
| docs | 문서 변경 |
| chore | 환경 설정 |
| style | 코드 포맷 변경 |
| perf | 성능 개선 |

### Example

- feat: 회원가입 구현
- fix: 중복 가입 오류 수정
- refactor: 회원 조회 개선
- test: 회원가입 테스트 추가

## 3. Branch Convention

| Branch | Description |
|---|---|
| main | 안정화된 코드 |
| develop | 개발 코드 통합 |
| {type}/{작업 영역} | 작업 브랜치 |

- 작업 브랜치는 develop에서 생성한다.
- type은 Commit Convention의 type을 사용한다.
- 비슷한 작업은 같은 브랜치 이름을 사용한다.
- main, develop에 직접 커밋하지 않는다.
- PR을 통해 코드를 병합한다.
- 병합이 완료된 작업 브랜치는 삭제하고, 다음 작업 때 최신 develop에서 같은 이름으로 다시 생성한다.
- 병합된 브랜치에 이어서 커밋하지 않는다.

### Example

- chore/setup
- feat/member
- feat/auth
- docs/readme

### 작업 시작

```bash
git checkout develop
git pull
git checkout -b chore/setup
```

## 4. Development Workflow

1. 요구사항 정의
2. Issue 생성
3. 작업 브랜치 생성
4. 설계 및 구현
5. 테스트
6. Commit 및 Push
7. PR 생성
8. 코드 리뷰
9. Merge

## 5. Pull Request

- 하나의 PR에는 하나의 작업을 포함한다.
- 관련 Issue를 연결한다.
- 변경 사항과 테스트 결과를 작성한다.
- 코드 검토 후 병합한다.
