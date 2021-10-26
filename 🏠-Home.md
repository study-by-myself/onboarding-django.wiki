Welcome to the onboarding-django wiki!

## 구현한 방법과 이유

기술 스택이나 디렉토리 구조가 궁금하다면 [이 문서](https://github.com/study-by-myself/onboarding-django/wiki/%F0%9F%93%96-README#tech-spec)를 참조하십시오.

장고를 선택한 이유는 마감시간 전까지 요구사항을 빠르게 구현할 수 있기 때문입니다.

ViewSets으로 CRUD를 간단하게 구현했습니다.

DRF로 rest api를 만들었습니다.

settings.py에 rest framework에서 제공하는 pagination 설정을 추가하였습니다.

회원 가입 시 검증과정이 필요하므로 validated_data를 추가하여 create을 overriding 했습니다.

rest framework에서 기본적으로 제공하는 login을 그대로 썼습니다.

login / logout 시 기본 redirect 경로가 `account/profile`로 되어있어 이를 settings.py에서 `/post`로 redirect 되게끔 변경해주었습니다.

데이터베이스는 SQLite를 사용했습니다. 상용서비스가 아니라 빠르고 간단하게 구현할 목적이기 때문입니다.

재사용성과 확장성을 고려하여 회원가입 / 로그인 / 로그아웃을 관리하는 앱과 게시판 CRUD를 관리하는 앱을 분리하였습니다.

## 자세한 실행 방법

[How to run](https://github.com/study-by-myself/onboarding-django/wiki/%F0%9F%93%96-README#how-to-run) 항목을 참고하십시오.

실행중인 서버 페이지에서 여러가지 api를 실행해볼 수 있습니다.

- 글 작성은 로그인을 해야만 가능합니다.

- 수정/삭제는 본인의 글만 가능합니다.

- default pagination은 5개로 설정했습니다.


## api 명세

[API Documents](https://github.com/study-by-myself/onboarding-django/wiki/%F0%9F%8D%8E-API-Document) 항목을 참조하십시오.

