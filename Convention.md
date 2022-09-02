# Commit Convention

[AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `test` : 테스트 코드 작성 및 수정
- `style` : 컴포넌트 스타일 및 테마 변경 등의 수정 사항
- `chore` : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경)
- `setting` : Eslint, dependency, config 파일 등의 수정 사항
- `docs` : README 파일 수정

```bash
git commit -m “feat: Footer Component 구현”

git commit -m “setting: lint fix”
```

# Branch Guide
### flow

항상 작업은 본 레포지토리가 아닌 Fork를 통해 본인 레포지토리로 옮긴 후 진행합니다.
본인 레포지토리에서 브랜치 생성 후 진행합니다.

브랜치 이름은 [actions]-[기능명] 처럼 하이픈으로 구분합니다.

### actions

- feat : 새로운 기능 추가작업 브랜치 
- fix : 기능 수정중인 브랜치
- refactor : 코드 구조 수정중인 브랜치

### merge

merge 시에는 반드시 먼저 본 레포지토리의 dev에서 pull을 시행해 충돌을 확인->해결한 후
본 레포지토리의 dev브랜치에 pull request 넣으시면 됩니다.
