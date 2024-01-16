# Jira 활용 규칙
## Jira Timeline 활용 규칙
* Issue의 종류는 Epic, Story, Subtask, Task 4가지 사용

### Epic
* 큰 시스템 단위로 작성한다
* ex) 사용자 인증 시스템, 계좌 관리 시스템

### Story
* 유저가 서비스를 사용할 때 발생할 수 있는 시나리오 관점으로 작성한다
* 양식: "어떤 화면"에서 "어떤 기능"을 사용할 수 있다
* ex) 나의 정보 페이지에서 회원 탈퇴를 할 수 있다

### Subtask
* 각 Story의 하위에 추가되는 Child Issue
* Subtask는 하나의 Git Branch와 1:1로 대응된다
* Sprint 단위로 추가한다

### Task
* Story로 표현할 수 없는 다양한 작업을 수행할 때 사용
* ex) 개발환경 구축, CI/CD 구축, 온프레미스 환경 서버 구축, 사용하는 툴 버전 업데이트