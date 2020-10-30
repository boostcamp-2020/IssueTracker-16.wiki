### API 명세서
- https://documenter.getpostman.com/view/12312893/TVYJ6xUf

### 기능명세서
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

# API 명세
## 레이블
### 전체 목록 조회
```http
GET /api/labels
```
- response
```
[ { num, name, color, description }, ... ]
```
### 단일 레이블 조회
```http
GET /api/labels/:num
```
- response
```
{ num, name, color, description }
```
### 레이블 추가
```http
POST /api/labels
```
- request data
```
{ name, color, description }
```
- response
```
{ success }
```
### 레이블 삭제
```http
DELETE /api/labels/:num
```
- response
```
{ success }
```
### 레이블 수정
```http
PUT /api/labels/:num
```
- request data: 
```
{ name, color, description }
```
- response
```
{ success }
```
