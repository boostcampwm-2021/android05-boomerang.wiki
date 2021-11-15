## Android05 - KotlinIsGood Week4 Sprint

### 구현해야 할 남은 기능들

1. VideoDoodleLight RecyclerView Item 삭제 기능
1. 옵션 페이지 - 오픈소스 라이선스 페이지 구현
1. VideoDoodle 동영상 공유 기능
1. 휴지통 삭제.

#### 음성메모
1. 음성메모 작성
1. 음성메모 합성
1. 음성메모 확인
1. 음성메모 DB (Text, 시간 저장)
1. 음성메모 실시간 텍스트 이동

### 개선할 기능들
1. 정렬기능
    - Bottom Sheet으로 처리?
1. Fragment 전환간에 Media 관리
1. 메모 목록화면에서 검색 / 정렬 시 스크롤 위치 최상단으로 고정

### UI/UX 개선
1. 화면 터치하면 키보드 내려가기
2. 화면별 UI/UX 개선

### Crashlythics 기반하여 에러 처리
- CircularEncoder에서 Lock을 가지지 못하는데 접근하려는 문제 해결
- 비디오가 준비되지 않았는데 뒤로 가기 등으로 stop하였을 때 에러 발생
    - Play 버튼을 눌렀을 때 Mediaplayer가 준비되게 하였는데, onViewCreated 단계로 바꿔보자.

### 작업 우선순위 정리

#### 박태현
1. 비디오 에러 해결
2. CircularEncoder에서 Lock 가지지 못하는데 접근하려는 문제 해결
3. 옵션 - 오픈소스 라이선스 페이지 구현
4. VideoDoodle 동영상 공유 기능

#### 최연두
1. 실시간 음성 인식(STT)
2. 시간대 저장
3. 음성 버퍼 혹은 음성 파일 만들기
	4. 음성 버퍼
		5. 쌓인 버퍼에서 음성파일 저장
	6. 음성파일
		7. muxer를 이용해 음성파일 합성
4. DB에 저장
5. 메모목록화면에 보여지기
6. 음성메모화면 보여지기(음성 재생 및 음성텍스트 지원)
7. 음성텍스트 시간 이동 지원

#### 최진형
1. RecyclerView 아이템 삭제
1. Fragment전환 간 exoplayer 관리
3. 정렬 BottomSheet
4. 메모 목록 검색/ 정렬 시 스크롤 상단 위치