## Workflow
- 작업 단위 이슈에 올리기 (issue template)
- 작업 할 이슈를 칸반 보드 `In progress` 에 옮기기
- 작업 할 이슈에 대한 브렌치 생성하기 (있으면 생략)
- `git fetch upstream develop` 으로 기존작업들 `fetch` 하고 작업 시작하기
- 이슈에 대한 작업(만!) 진행하고 `commit/push` 하기 (commit message template)
- `pull request` 날리기 (pull request 지키기)
- 리뷰어의 approve가 나면 develop branch에 merge하기

## Branch strategy
- `GitHub flow`
- default branch: `develop`
- `develop`에서 `feature/기능이름`으로 브렌치 생성하기
- `local`의 `feature/기능이름`에서 `origin`의 `feature/기능이름`으로 `push` 날리기
- `origin`의 `feature/기능이름`에서 `upstream`의 `develop`으로 `pull request` 날리기

## Coding convention
