## Day 2
Web
- Done
  - express generator로 초기 세팅
  - sequelize install 
  - eslint 세팅
   - 연동하는 과정에서 오류가 발생하여서 그 오류를 해결하는 과정에서 많은 시간이 걸림
- To do
  - Sequelize 세팅
  - DB 생성 및 초기값 설정

iOS
- Done
  - label, milestone 에 대한 기능 정리
  - GitHub project에 작업 내용 추가 
  - issue에는 in progress 에 추가될때 등록
  - readme 수정
- To do
  - 기초 Layout 작업
  - 프로젝트 초기 세팅 예정

## Day 3
- Web (김석중, 시경덕, 양아림)
  - Done
    - db기초 설정할 때 docker를 사용하여 작업
    - javascript server 와 db 연동하기 위해서 ORM 라이브러리인 sequelize 적용
    - 데이터 모델을 테이블로 작성
    - 각각 나눠서 테이블 코드 작성
    - 테이블 간의 관계를 만들어주는 작업 같이 진행 (association)
    - db 구축후에 seeder를 사용하여 초기 데이터를 생성
  - To do
    - react 프로젝트 세팅
    - label API 
- iOS (최철웅, 홍경표)
  - Done
    - label 에 관련된 layout 작업
    - 작은 단위로 나눠서 협업 포인트 만들어서 작업
    - PR과 Issue의 단위에 대해 고민
  - To do
    - milestone 작업
    - network 통신을 위한 세팅

## Day 4
- Web (김석중, 시경덕, 양아림)
  - Done
    - client 와 server에 각각 eslint를 적용하고, web 전체 디렉토리에 husky, lint-staged 설정
    - husky와 lint-staged를 적용하는 과정에서 오류가 생겨서 디렉토리 구조를 여러번 변경
    - Label 관련된 API 구현 
      - API 명세서에 작성한 생성, 조회, 수정, 삭제  API 
  - To do
    - Label API 약간 수정
    - milestone API 구현
    - 클라우드 설정 및 API 서버 배포

- iOS
  - Done
    - 최철웅
      - 로그인 view 구현
      - network 세팅 완료
      - 마일스톤 관련 UI 구현
    - 홍경표
      - color picker 구현
      - network 세팅 완료
      - 마일스톤 관련 UI 구현
  - To do
    - API 적용 및 테스트
    - 상세 UI 구현

## Day 5
- Web (김석중, 시경덕, 양아림)
  - Done  
    - Label 관련 CRUD 리팩토링
      - 코드 가독성 높임
    - Milestone 관련 CRUD API 구현
    - 각각의 함수 내에서 처리하던 에러를 에러 핸들러 모듈을 생성하여 한번에 처리할 수 있도록 리팩토링
    - ncloud 서버 초기세팅
      - docker 설치
      - node 설치
    - 클라우드 서버 url에 도메인 추가
  - To do
    - 문서 작업 예정
      - readme
      - wiki

- iOS (최철웅, 홍경표)
  - Done
    - label의 변경사항을 label 리스트에서 적용
  - To do  
    - API 적용 