# Commit Convention
- [ADD]: 신규 파일 추가
- [UPDATE]: 코드 변경이 일어날 때
- [REFACTOR]: 코드를 리팩토링 했을 때
- [FIX]: 잘못된 링크 정보 변경, 필요한 모듈 추가 및 삭제
- [REMOVE]: 파일 제거
- [STYLE]: 디자인 관련 변경사항
- [DOCS]: 문서 작업

# Branch Guide
### flow

항상 작업은 본 레포지토리가 아닌 Fork를 통해 본인 레포지토리로 옮긴 후 진행합니다.
본인 레포지토리에서 브랜치 생성 후 진행합니다.

브랜치 이름은 [actions]-[기능명] 처럼 하이픈으로 구분합니다.

### actions

- feature : 새로운 기능 추가작업 브랜치 
- fix : 기능 수정중인 브랜치
- refactor : 코드 구조 수정중인 브랜치

### merge

merge 시에는 반드시 먼저 본 레포지토리의 dev에서 pull을 시행해 충돌을 확인->해결한 후
본 레포지토리의 dev브랜치에 pull request 넣으시면 됩니다.
