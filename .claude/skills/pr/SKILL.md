---
name: pr
description: "PR 올려줘", "PR 만들어줘" 요청에 사용. 작업 브랜치의 커밋을 점검하고 push한 뒤 PR 템플릿 형식으로 develop 대상 GitHub PR을 만든다. 병합은 하지 않는다.
---

# PR 생성

## 사전 확인 (하나라도 걸리면 멈추고 알린다)
1. `gh auth status`: 로그인이 안 되어 있으면 `gh auth login`을 안내한다.
2. 현재 브랜치가 `feature/*`인지 확인한다. `main`, `develop`이면 중단한다.
3. `git status`: 커밋되지 않은 변경이 있으면 알리고 작업 단위 커밋을 제안한다. 임의로 커밋하지 않는다.
4. `git log --oneline origin/develop..HEAD`: 올릴 커밋이 없으면 중단한다.
5. 커밋 메시지가 `CONTRIBUTING.md` 형식(`type: 작업 내용`)인지 확인하고, 어긋나면 알린다.
6. 이슈 확인: 브랜치 이름 끝의 숫자로 `gh issue view <번호> --json title,state`를 실행한다.
   - 실패하거나, 결과가 이슈가 아니거나(PR 번호), 이미 닫힌 이슈면 중단하고 알린다.
   - 이슈 번호를 추측하거나 다른 값으로 대신하지 않는다.

## 승인받기
아래 내용을 보여주고 승인받은 뒤 실행한다.
- 브랜치, 커밋 목록, PR 제목, PR 본문 초안

## 실행
1. `git push -u origin <브랜치>`
2. PR 제목은 이슈 제목을 쓴다. 이슈 번호는 사전 확인 6에서 확인한 번호다.
3. PR 본문은 `.github/PULL_REQUEST_TEMPLATE.md` 형식을 그대로 따른다.
   - 관련 Issue: `Closes #<번호>`
   - 작업 내용: `git log origin/develop..HEAD`의 커밋과 `git diff --stat origin/develop...HEAD`의 파일만 근거로 쓴다. 이미 병합된 커밋 내용은 넣지 않는다. (`human-writing` 원칙)
   - 테스트: 실제로 실행한 것만 쓴다. 실행하지 않았으면 "미실행"으로 쓰고 지어내지 않는다.
4. 본문을 임시 파일에 저장하고 PR을 만든다.
   `gh pr create --base develop --head <브랜치> --title "<제목>" --body-file <임시 파일>`
5. 생성된 PR 주소를 알려준다.

## 하지 않는 것
- 병합(`gh pr merge`), force push, 다른 브랜치 push
- CI 결과 확인은 요청할 때만 한다: `gh pr checks`
