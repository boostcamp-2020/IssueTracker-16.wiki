# Ground Rule

### Git 브랜치 전략
  * 여러 전략 중 몇몇 캠퍼분들에게 익숙한 Git Flow를 사용하기로 함.
    > 참고 [Git Flow 개념 이해하기](https://uxgjs.tistory.com/183)
### .gitignore 생성
  * gitignore.io
  * [Swift, macOs, Xcode, CocoaPods, Node, react, Intellij]
### 폴더 분할
    * server / client / iOS
### 커밋 메시지 규칙
  > 참고
  > https://github.com/connect-foundation/2019-10/pull/237/commits

    ```
    # [client | server | iOS] <타입>: <제목>
    여기에 제목
    ##### 제목은 최대 50 글자까지만 입력 ############## -> |

    # 본문은 아래에 작성
    여기에 본문
    ######## 본문은 한 줄에 최대 72 글자까지만 입력 ########################### -> |

    # 꼬릿말은 아래에 작성: ex) #이슈 번호

    # --- COMMIT END ---
    # <타입> 리스트
    #   feat    : 기능 (새로운 기능)
    #   fix     : 버그 (버그 수정)
    #   refactor: 리팩토링
    #   style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
    #   docs    : 문서 (문서 추가, 수정, 삭제)
    #   test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
    #   chore   : 기타 변경사항 (빌드 스크립트 수정 등)
    # ------------------
    #     한글로!
    #     제목 끝에 마침표(.) 금지
    #     제목과 본문을 한 줄 띄워 분리하기
    #     본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
    #     본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
    # ------------------

    ```
    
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