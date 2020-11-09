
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
- response status code

code | 설명
--- | ---
200 | 정상적으로 생성
404 | 조회를 요청한 번호가 없는 경우
500 | 내부 서버 에러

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
- response status code

code | 설명
--- | ---
200 | 정상적으로 생성
409 | 레이블 이름이 이미 존재하는 경우
500 | 내부 서버 에러

- response
```
{ 
  success,
  message: 에러시에만 에러 메시지가 응답에 포함됨
}
```
### 레이블 삭제
```http
DELETE /api/labels/:num
```

- response status code

code | 설명
--- | ---
200 | 정상적으로 삭제
404 | 삭제를 요청한 번호가 없는 경우
500 | 내부 서버 에러

- response
```
{ 
  success,
  message: 에러시에만 에러 메시지가 응답에 포함됨
}
```
### 레이블 수정
```http
PUT /api/labels/:num
```
- request data: 
```
{ name, color, description }
```

- response status code

code | 설명
--- | ---
200 | 정상적으로 수정
404 | 수정을 요청한 번호가 없는 경우
500 | 내부 서버 에러

- response
```
{ 
  success,
  message: 에러시에만 에러 메시지가 응답에 포함됨
}
```