# Commit Convention

[AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `test` : 테스트 코드 작성 및 수정
- `style` : 컴포넌트 스타일 및 테마 변경 등의 수정 사항
- `chore` : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경)
- `setting` : Eslint, dependency, config 파일 등의 수정 사항
- `docs` : README 파일 수정 등 문서 작업

```bash
git commit -m “feat: Footer Component 구현”

git commit -m “setting: lint fix”
```

# Git Flow

1. 작업은 항상 `develop` 브랜치에서 분기하여 작업합니다.
2. 브랜치 이름은 [actions]-[기능명] 처럼 하이픈으로 구분합니다. (ex. feat-login-api)
3. 작업이 끝난 후 `develop` 브랜치를 `pull` 받아 `conflict` 여부를 확인합니다.
4. `conflict`가 발생했다면 해결하고, 그렇지 않다면 `develop` 브랜치로 `Pull Request` 요청을 합니다.
5. 모든 `Pull Request`는 팀원들의 리뷰를 거친 뒤 `merge`합니다.
6. `develop` 브랜치로 모든 작업 사항들이 합쳐지면 `master` 브랜치로 `merge`합니다.


### actions

- feat : 새로운 기능 추가작업 브랜치 
- fix : 기능 수정중인 브랜치
- refactor : 코드 구조 수정중인 브랜치

# ISSUE

- 개발 간 이슈 발생 시 Issues 탭에 등록하여 문제를 공유합니다.
