Welcome to the Pintos-User-Program wiki!

# 위키 관리 목적
팀 단위 협업 사항, Project 관리, Convention을 관리합니다.

# Commit Convention

* [ADD] : 새로운 기능 추가
* [FIX] : 버그 수정
* [DOCS] : 문서 수정
* [STYLE] : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
* [REFACTOR] : 코드 리펙토링
* [TEST] : 테스트 코드, 리펙토링 테스트 코드 추가
* [CHORE] : 빌드 업무 수정, 패키지 매니저 수정

이 컨벤션은 무조건 대문자
예시 git commit -m "[ADD] example.c example.c 추가"

# Wiki Post Convention
| 대분류는 각각의 페이지를 사용하며, 하위 글을 작성할 경우 아래 태그에 각각의 타이틀을 덧붙여 글을 작성합니다.

* [MEETING NOTE: 2025.05.13.] : 회의록
* [ISSUE TRACKING] : 특정 이슈의 추정 과정을 기록 (`project`의 `issue` 해결 과정을 포스트 형식으로 정리)
* [DEVLOG] : 기능 구현 과정을 정리
* [NOTE] : 잡다한 기록