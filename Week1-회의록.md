## Ground Rule 결정
### Git 브랜치 전략
  * 여러 전략 중 몇몇 캠퍼분들에게 익숙한 Git Flow를 사용하기로 함.
    > 참고 [Git Flow 개념 이해하기](https://uxgjs.tistory.com/183)
### 브랜치 네이밍
```
master
|\_dev
   |__dev_web
        |   \_feat/server/{기능}
        |   \_feat/client/{기능}
   |__dev_iOS
        |   \_feat/iOS/{기능}
|\_release
```
### .gitignore 생성
  * `Swift`, `macOs`, `Xcode`, `CocoaPods`, `Node`, `react`, `Intellij`
    > https://www.toptal.com/developers/gitignore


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

## 데이터베이스 모델링
<div align="center">

![모델 정의](https://user-images.githubusercontent.com/44656036/97143785-b0041680-17a6-11eb-9164-876fed6305ac.png)

</div>

## 서버 기능 분석
  * 레이블
    * 리스트
    * 추가
    * 삭제
    * 수정
  * 마일스톤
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