### notice

1. 이슈단위로 브랜치를 생성합니다. (작은 이슈여도 티켓 발급하고 작업합시다!)

2. 이슈트래킹을 위해 커밋메시지에 티켓 번호를 명시합니다.
ex) [#19] Vue 환경 구축

3. 커밋메시지는 한글, 영어 자유로 합시다.

---

### flow

0. 작업은 fork 후 개인 repo에서 진행해주세요.

1. 로컬브랜치 생성(develop -> feature/[Ticket_No])
- git checkout -b feature/19

2. 로컬브랜치에서 작업

3. 로컬브랜치에서 개인 원격 브랜치로 push
- git push origin feature/19

4. 개인 원격 브랜치에서 bangstagram의 develop으로 pr을 요청해주세요.

5. 리뷰 후 develop merge

6. 다시 작업을 위해 develop을 갱신해줍니다.
- git fetch origin develop
- git checkout origin/develop
- git branch -d develop
- git checkout -b develop

7. 다시 1번 부터 ㄱㄱ