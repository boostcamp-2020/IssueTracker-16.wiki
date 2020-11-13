## Day 2
Web (김석중, 시경덕, 양아림)
- Done
    - API 구현 완료
        - Issue 추가, 수정, close
        - comment 추가, 수정
        - label 지정, assignee 지정
        - Issue 조회, Milestone 조회 API 에 open, closed 개수 추가
    - postman 문서 페이지 단위로 수정
    - pivot table 명 수정
    - 리스트 페이지 수정
        -  리스트 데이터 호출 위치 변경
        -  리스트 헤더 데이터 추가
- To do
    - OAuth 구현 (다시 계획)


iOS (최철웅, 홍경표)
- Done
    - 마일스톤 탭 API
    - DetailVC-BottomSheetVC 구조 개선
    - AddAlertVC 저장 터치 시 유효성 체크
    - Delete 기능 버그 수정
    - 레이블 배경색에 따라서 다른 글씨색 설정(검/흰)
    - 자잘한 버그
- To do
    - 수정된 API 명세에 맞게 요청, 모델 수정
    - 이슈 추가, 편집 구현
    - 이슈에 레이블 여러개 달도록
    - 이슈 close

## Day 3
- OAuth 관련 문제 논의..
Web (김석중)
- Done
    - JWT 토큰 관련 발급, 인증 모듈 구현
    - status code 상수 파일 분리
    - 서버 응답의 코드와 메시지를 매직넘버, 매직스트링에서 상수로 변경
    - 유저 관련 API 추가
        - 로그인
        - 회원가입
        - 유저 전체 조회
        - 토큰 인증
    - 에러 핸들링 추가
- To do
    - 중간 배포
    - 해야될 목록 정리 및 페이지 구현
 
Web (시경덕)
- Done
	- gitHub OAuth API 기능 구현
	- issue 목록 정렬 수정
- To do
	- gitHub OAuth 로그인 후 받아온 사용자 정보 관리

Web (양아림)
- Done
    - 각각의 List Page 레이아웃 수정
    - 아이콘 추가
    - 이슈 삭제 API  (모델 수정)
    - Issue List와 milestone List에 open/closed 필터 적용기능 구현
- To do
    - Label 생성 및 수정 컴포넌트
    - Issue 상세 페이지 레이아웃


iOS (최철웅)
- Done
    - gitHub OAuth AccessToken 받아와서 로그인 진행
    - apple OAuth token 받아와서 로그인 진행
    - 이슈 추가 및 편집 구현
    - 코멘트 추가 및 수정 구현
- To do
    - 마크다운 구현

iOS (홍경표)
- Done
    - 이슈 삭제 로직 완료 
    - 레이블 삭제 구현
    - 마일스톤 삭제 구현
- To do
    - 이슈 삭제 API 적용

## Day 4
Web (김석중)
- Done
    - dotenv 샘플 파일 추가
    - 중간 배포
    - 배포시 발견한 버그 수정
        - 모델 변경으로 인한 쿼리문 미동작
- To do
    - 이슈 상세 페이지 구현(레이아웃 및 API) 
    - 남은 페이지 구현
Web (시경덕)
- Done
    - gitHub OAuth 로그인 구현
    - gitHub OAuth 인증과정 web 과 iOS에서 둘다 적용 가능하게 구현
- To do
	- 로그인 페이지
	- 로그인 기능

Web (양아림)
- Done
    - 레이블 생성 컴포넌트 추가
    - 레이블 생성 시 입력 데이터 유효성 검사 기능 구현
    - 레이블 생성 시 만들어질 레이블 미리보기 기능 구현
- To do
    - 이슈 리스트 화면 추가 구현
        - 필터

iOS (최철웅)
- Done
    - 이슈 목록 레이아웃 
    - 마크다운 적용
    - label 입력 시 애니메이션 적용

- To do
    - 코멘트 마크다운 수정
    - 레이블 개수 많아질 때 구현

iOS (홍경표)
- Done
    - 이슈 목록화면 필터, 검색 구현

- To do
    - 필터 로직 수정

## Day 5
Web (김석중)
- Done
    - 이슈 상세 페이지 API
	    - 코멘트 추가
	    - 제목 수정
	    - 이슈 열기/닫기
	- 이슈 상세 페이지 팝업
	    - 담당자 목록 조회
	    - 라벨 목록 조회
	    - 마일스톤 목록 조회

Web (시경덕)
- Done
    - 로그인 페이지
    - 로그인, 로그아웃 상태 변경

Web (양아림)
- Done
    - 이슈 목록 페이지 필터링
    - 이슈 목록 페이지 어싸이니 이미지 추가
	- 이슈 목록 페이지 검색 쿼리 변환

iOS (최철웅, 홍경표)
- Done
    - 이슈, 레이블, 마일스톤 지정 구현
    - 필터 구현
    - 버그 수정

- To do
    - 지정 후 데이터 리로드 수정
    - 모든 이슈 닫기



