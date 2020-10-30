
    
# 산출물

### 데이터 모델링
  * dbdiagram.io 사용
  * https://dbdiagram.io/d/5f9662dd3a78976d7b791f5f
  * ![Untitled](https://user-images.githubusercontent.com/44656036/97143785-b0041680-17a6-11eb-9164-876fed6305ac.png)

### 기능명세서
  * 레이블 (1주차)
    * 리스트
    * 추가
    * 삭제
    * 수정
  * 마일스톤 (1주차)
    * 리스트
    * 추가
    * 삭제
    * 수정
  * 이슈
    * 이슈 목록 
    * 삭제
    * 추가
    * 필터
    * 커멘트 추가
    * 커멘트 수정
    * 마일스톤 지정
    * 레이블 지정
  * 로그인
    * OAuth Github (필수)
    * 로컬 로그인, 회원가입 (선택)

### week 1 상세 기능 API 명세
  * 레이블
    * 전체 목록 조회
      * request uri: `GET /api/labels`
      * response: `[{ num, name, color, description } , ...]`
      * 레이블 이름, 배경색, 설명 한 줄로
    * 단일 레이블 조회
      * request uri: `GET /api/labels/:num`
      * response: `{ num, name, color, description }`
    * 추가
      * request uri: `POST /api/labels`
      * request data: `{ name, color, description }`
      * response: `{ success }`
    * 삭제
      * request uri: `DELETE /api/labels/:num`
      * response: `{ success }`
    * 수정
      * request uri: `PUT /api/labels/:num`
      * request data: `{ name, color, description }`
      * response: `{ success }`
  * 마일스톤
    * 리스트
      * request uri: `GET /api/milestones`
      * response:
      ```js
      [
        { 
          num, 
          title, 
          dueDate, 
          description, 
          openedIssues,
          closedIssues
        },
        ...
      ]
      ```
    * 추가
      * request uri: `POST /api/milestones`
      * request data: `{ title, dueDate, description }`
      * response: `{ success }`
    * 삭제
      * request uri: `DELETE /api/milestones/:num`
      * response: `{ success }`
    * 수정
      * request uri: `PUT /api/milestones/:num`
      * request data: `{ title, dueDate, description }`
      * response: `{ success }`

### API 명세서
- https://documenter.getpostman.com/view/12312893/TVYJ6xUf

### iOS 기능 명세
  * https://docs.google.com/spreadsheets/d/1IujeyVnJQMxBj4svZm9n7yNFfdhYMCcLaFe3nrVelfk/edit#gid=0

### 서버 도메인
- http://issue-tracker.kro.kr