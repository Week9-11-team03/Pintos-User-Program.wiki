Welcome to the Pintos-User-Program wiki!

# 위키 관리 목적
팀 단위 협업 사항, Project 관리, Convention을 관리합니다.

# Commit Convention

* [FEAT] : 새로운 기능 추가
* [FIX] : 버그 수정
* [DOCS] : 문서 수정
* [STYLE] : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
* [REFACTOR] : 코드 리펙토링
* [TEST] : 테스트 코드, 리펙토링 테스트 코드 추가
* [CHORE] : 빌드 업무 수정, 패키지 매니저 수정

이 컨벤션은 무조건 대문자
예시 git commit -m "[ADD] example.c example.c 추가"

# Wiki Post Convention
위키 페이지 분류 및 작성 용도입니다. 괄호 안은 각 글의 제목 형식이며, 마크다운 형식을 이용해 글의 depth를 다양화하도록 합니다.

* [MEETING NOTE] : 회의록을 정리합니다. (# 2025.05.03.)
* [ISSUE TRACKING] : 특정 이슈의 추정 과정을 기록 `project`의 `issue` 해결 과정을 포스트 형식으로 정리. (# 커널 main 함수 작동 오류)
* [DEVLOG] : 기능 구현 과정을 정리 (printf 시스템 콜 구현)
* [NOTE] : 잡다한 기록 (# 마일스톤 재설정 필요할듯 합니다 등)