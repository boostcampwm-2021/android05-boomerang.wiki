# Android 5조 - KotlinIsGood

## 참가자


| K017 | K025 | K057 |  K060 |
| -------- | -------- | -------- | -------- |
| 민호기     | 박태현     | 최연두     | 최진형    |


## 개발환경

- Android Studio Arctic Fox 2020.3.1. Patch 3.
- JDK 1.8
- Android SDK
    - max: 30
    - min: Not Yet


## Team Ground Rule
- 미팅 방법: Zoom 회의실 37
- 지각 관리: 아무도 지각을 하지 않을 것이다 -**호스트라다무스's 예언** -
- 방향성: **협업 중심!!**


### 피드백 전달 방식
 피드백은 칭찬부터! (ex. Pull Request 리뷰)
 상대방 의견을 존중!


### 데이터 수집 방식
- 정보로서의 데이터
    - 신뢰성 (구글 공식문서, 구글 안드로이드 유튜브 채널 동영상, 구글 Medium, 구글 Github, 코틀린 공식 문서)
    - 다수의 검증 Stackoverflow


### 코드 리뷰
- 규칙으로 정한 컨벤션 언급해주기
- 의도가 잘 드러나도록 리뷰해주기
- 궁금한거 물어보기


### 이슈 문서화
- 목요일, 코드프리징을 6시에 끝내고 1시간 내로 한 주간 겪은 이슈를 문서화하는 작업
 
## PR & Commit 전략
**PR은 스토리 단위 작성**
**스토리는 UI Component 단위로 작성**
**Commit은 task 단위 작성**
**모든 PR에 리뷰요청**
**Merge는 작성자가 책임지고 하자!**

### 결정 이유:
1. Task 단위로 PR작성 시 너무 많이 생긴다
2. Merge 하기 전 리뷰를 받아야 하므로 PR이 너무 자주 생기면 이후 작업에 대한 미뤄짐이 발생한다
3. PR 단위가 Task단위이면 PR로 의도를 설명하기에 충분치 않다
4. 스토리 단위로 하면 PR을 열어놓은 상태에서 수정도 가능하다
5. 따라서 스토리가 충분히 작아야한다
6. 그래서 스토리는 UI Component 단위다

## 이슈 전략
### 스토리 단위
태스크는 체크표시로

PR 제목 == 이슈 제목
태스크 제목 == 이슈 체크리스트

## GitHub 브랜치 전략
### 큰 분류:
- master(==main): 
    - 한 주마다 release를 거쳐 데모영상으로 사용될 수 있는 프로젝트가 들어있는 브랜치
    - 주차별 tagging
- release: 
    - 추가 기능 개발을 멈추고 버그 수정 후 master로 보내는 브랜치
    - naming: release/*
- develop:
    - 기능 개발을 담당하는 브랜치
    - feature 브랜치의 기능 구현 사항들을 모으는 브랜치
- feature:
    - 세부 기능을 개발하는 브랜치
    - 각 feature 별로 기능을 구현하는 브랜치
    - naming: feature/*

### UI
고려사항: 접근성, CustomView, MotionLayout,
- Material Design 적용

### Github 사용규칙:
Backlog: Issue, Projects 탭 활용
프로젝트 관리: Projects의 칸반보드 활용

- ![image](https://user-images.githubusercontent.com/75981415/138625716-5dcac569-5a25-4beb-8dfe-3ed1d963948c.png)

    feat,
    fix,
    docs(READ ME),
    style(cmd+alt+L),
    refactor,
    test,
    build(gradle),
    chore(패키지 관리),
    revert

Git Commit Template 플러그인 사용
Conflict는 IDE에서 해결하기
-> Rebase, Merge 두 방법 활용해보기


## Naming Convetion
Android Studio에서 Warning을 날려주지 않도록~~


### XML Convention
| UI Component | Naming Rules | Example |
| -------- | -------- | -------- |
| View     | snake_case | TextView: tv     |
| ViewGroup| snake_case | LinearLayout: container |


**ex)**
[컴포넌트]_ [화면]_ [기능]_[item]
btn_main_submit_id
btn_main_submit_password

| 파일명 | Naming Rules | Example |
| -------- | -------- | -------- |
| fragment_| snake_case | fragment_[main] |
| activity_| snake_case | activity_[main] |
| item_| snake_case | item_[쓰는 녀석의 id] |
| menu_| snake_case | menu_[쓰는 녀석의 id] |

|Drawable| naming Rules |Example|
| ----- | ----- | ----- |
| background|snake_case |background_[쓰는 녀석의 id] |

### Coding Convetion
| 함수 Naming Rules |
| ---------------- |
| get -> return 값 존재해야함 |
| set -> 속성/설정 등록 |
| fetch -> from server |
| load -> from db |
| Boolean을 리턴하는 함수 -> is/has 문맥상 알아서 판단 |
| nullable -> [OrNull] |

| 변수 Naming Rules |
| ---------------- |
| Boolean 타입 -> is/has 문맥상 알아서 판단 |

### 