# 1. 코드 스타일

* **`함수명 / 변수명`**:  **카멜케이스**를 사용한다. [첫글자는 소문자, 단어바뀔때마다 대문자]
  * ex) loadUserData, showErrorDialog

* **`클래스명`**: **파스칼케이스**를 사용한다. [단어의 첫글자는 대문자]
  * ex) MainActivity, LoginFragment, UserViewModel

* **`상수명`**: **UPPER SNAKE CASE**를 사용한다. [모든 글자는 대문자로 쓰고, 단어는 _로 구분]
  * ex) REQUEST_CODE_PERMISSION


# 2. Commit Message Style

커밋 메시지는 아래와 같이 작성한다.

| Type     | Description                                                                 |
|----------|-----------------------------------------------------------------------------|
| feat     | 새로운 기능 구현                                                             |
| fix      | 기능에 대한 버그 수정                                                            |
| build    | 빌드 관련 수정                                                 |
| chore    | 패키지 매니저 수정, 그 외 기타 수정 (ex. 코드의 수정없이 설정을 변경한 경우, 자잘한 수정이나 업데이트)                                            |
| docs     | 문서 (README, 주석) 수정                      |
| style    | 코드 수정없이 style만 변경할 경우(ex. 들여쓰기같은 포맷이나 세미콜론 등을 빼먹은경우)                         | 
| refactor | 기능의 변화가 아닌, 코드 리펙토링 할 경우                                                   |
| test     | 테스트 코드 추가, 수정 |
| release  | 버전 릴리즈
| design   | 사용자 UI 디자인 변경 |
| perf     | 성능개선 |
| rename   | 파일 or 폴더명을 수정만 한 경우 |
| remove   | 파일 or 폴더명을 삭제만 한 경우 |

## - Commit message 작성 규칙

- **`[Type/#이슈번호] 설명`**
  - ex) [feat/#45] splash 화면 구현 추가 <br/><br/>



# 3. 브랜치 전략

- **master**: 최종 릴리스 브랜치
- **dev**: 다음에 배포할것을 개발하는 브랜치
- **feature 브랜치**: `Type/이슈번호-기능설명` 형식으로 브랜치를 생성합니다.
  - ex) `feature/16-검색기능-구현`, `refactor/32-검색기능-리펙토링`
- **release 브랜치**: 새로운 버전 배포를 위한 브랜치
- **`Git Flow`** 방식으로 진행한다.


# 4. 이슈 Convention
* [✨ feature 템플릿](https://github.com/wndnjs00/waterLog/blob/dev/.github/ISSUE_TEMPLATE/%E2%9C%A8-feature.md)
* [🐞 bug 템플릿](https://github.com/wndnjs00/waterLog/blob/dev/.github/ISSUE_TEMPLATE/%F0%9F%90%9E-bug.md)
* [⚒️ refactor 템플릿](https://github.com/wndnjs00/waterLog/blob/dev/.github/ISSUE_TEMPLATE/%E2%9A%92%EF%B8%8F-refactor.md)
* [🚀 deploy 템플릿](https://github.com/wndnjs00/waterLog/blob/dev/.github/ISSUE_TEMPLATE/%F0%9F%9A%80-deploy.md)


# 5.PR Convention
* [PR 템플릿](https://github.com/wndnjs00/waterLog/blob/dev/pull_request_template.md)