### 프로젝트 관리 방법

[github](https://github.com/team-pig/pig-frontend)의 **Issues**와 **Projects** 기능 이용

### 흐름

1. 페이지 단위로 Milestone을 사용
2. 자신이 맡은 페이지의 Issue를 발행 (최소 커밋 단위)
3. 커밋 시에 해당 Issue의 번호를 붙여줌
    1. 예시 ) feat : #6 도큐먼트 수정 기능 생성 완료
4. Projects - Project Management 칸반 차트에서 자신의 진행 상황을 지속적으로 업데이트

### Issues 사용 방법

- **Issue 생성(Issues 탭 내 Milestones에서 생성도 가능)**
    1. New issue 버튼 클릭
    2. 타이틀과 코멘트(내용) 입력
        1. Title : [Document] 도큐먼트 수정 기능 생성
    3. Assignee에 자신을 추가
        1. 만약 다른 사람이 맡기로 했거나, 담당자가 바뀌면 바꿔줘야 함
    4. Labels 붙이기
        1. 라벨은 Priority, Status, Type을 각각 선택
        2. 알맞는 Label이 없으면 새로 생성 후 팀원에게 알려야 함
    5. Projects에서 "Project Management" 선택
    6. 제출

- **Issue 다루기 - 해당 기능을 수정하려고 마음먹었을 때부터 흐름**
    1. 이슈는 해당 [Milestone](https://github.com/team-pig/pig-frontend/milestones)에서 찾는 게 빠릅니다😊
(혹은 라벨을 클릭하거나 asignee로 필터링 할 수도 있습니다.)
    2. 해당 이슈를 클릭
    3. 우측 Projects에서 card를 In progress로 바꾸기
    4. ~ 개발 중 ~
    5. 해당 기능 커밋 시 #__close 이슈번호__를 써주기
    6. PR한 후 merge가 끝나면 해당 이슈는 close 해주기
    (이 부분은 gh cli를 쓰면 더 편하다고 해서 제가 실험해보고 말씀드릴게요😆)
    7. Projects 칸반은 이슈가 close되면 자동으로 Done으로 바뀜
    (8. Done(~Yesterday) 버킷으로는 제가 바꿀거니까 그냥 두시면 됩니다)

### 약속

- 에러가 나는 지 확인 한 후 commit, PR 합니다.

### commit rules
- add : asset 추가... 하는경우 (이미지 파일)
- feat : 새로운 기능 추가, view 포함
- edit : 코드를 수정한경우 (fix가 아님)
- fix : 버그 수정
- docs : 문서 수정 (readme)
- style :  css style code 수정
- refactor : 코드 리팩토링
- upstream merge :
- PR
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 패키지 매니저 수정


