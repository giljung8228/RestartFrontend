---
name: pr
description: "PR 올려줘", "PR 만들어줘" 요청에 사용. 작업 브랜치의 커밋을 점검하고 code-review를 거친 뒤 push하고, PR 템플릿 형식으로 develop 대상 GitHub PR을 만든다. 병합은 하지 않는다.
---

# PR 생성

## 사전 확인 (하나라도 걸리면 멈추고 알린다)
1. `gh auth status`: 로그인이 안 되어 있으면 `gh auth login`을 안내한다.
2. 현재 브랜치가 `{type}/{작업 영역}` 형식인지 확인한다. `main`, `develop`이면 중단한다.
3. `git fetch origin` 후 `git status`: 커밋되지 않은 변경이 있으면 알리고 작업 단위 커밋을 제안한다. 임의로 커밋하지 않는다.
4. `git log --oneline origin/develop..HEAD`: 올릴 커밋이 없으면 중단한다.
5. 커밋 메시지가 `CONTRIBUTING.md` 형식(`type: 작업 내용`)인지 확인하고, 어긋나면 알린다.
6. `gh pr list --head <브랜치> --state open`: 이 브랜치로 열린 PR이 이미 있으면 새로 만들지 않는다. push만 하고 기존 PR 주소를 알려준다.

## 코드 리뷰
1. `code-review` 스킬로 `origin/develop...HEAD` 범위를 리뷰한다.
2. [높음]이 있으면 PR을 만들지 않고 결과를 보여준다. 사용자가 진행하라고 하면 계속한다.
3. [중간], [낮음]은 PR 본문의 참고 사항에 한 줄씩 요약한다.

## 이슈 선택
1. `gh issue list --state open --limit 20`으로 열린 이슈를 보여주고 연결할 이슈를 묻는다.
2. 연결할 이슈가 없다고 하면 `Closes` 없이 진행한다.
3. 이슈 번호를 추측하거나 임의로 고르지 않는다.

## 승인받기
아래 내용을 보여주고 승인받은 뒤 실행한다.
- 브랜치, 커밋 목록, 코드 리뷰 결과, 연결할 이슈, PR 제목, PR 본문 초안

## 실행
1. `git push -u origin <브랜치>`
2. PR 제목: 선택한 이슈 제목. 이슈가 없으면 커밋 내용을 대표하는 `type: 작업 내용`
3. PR 본문은 `.github/PULL_REQUEST_TEMPLATE.md` 형식을 그대로 따른다.
   - 관련 Issue: `Closes #<번호>`, 이슈가 없으면 "없음"
   - 작업 내용: `git log origin/develop..HEAD`의 커밋과 `git diff --stat origin/develop...HEAD`의 파일만 근거로 쓴다. 이미 병합된 커밋 내용은 넣지 않는다. (`human-writing` 원칙)
   - 테스트: 실제로 실행한 것만 쓴다. 실행하지 않았으면 "미실행"으로 쓰고 지어내지 않는다.
   - 참고 사항: 코드 리뷰에서 나온 [중간], [낮음] 요약. 없으면 "-"
4. 본문을 임시 파일에 저장하고 PR을 만든다.
   `gh pr create --base develop --head <브랜치> --title "<제목>" --body-file <임시 파일>`
5. 생성된 PR 주소를 알려준다.

## 하지 않는 것
- 병합(`gh pr merge`), force push, 다른 브랜치 push
- CI 결과 확인은 요청할 때만 한다: `gh pr checks`
