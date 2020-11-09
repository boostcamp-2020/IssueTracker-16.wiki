## 라벨링(이슈-라벨)

### 라벨링 추가
```http
POST /api/labelings
```
- request data
```javascript
{ 
  issueNum, 
  labelNum 
}
```
- response status code

code | 설명
--- | ---
200 | 정상적으로 생성
404 | `issueNum`을 주지 않았거나, 요청한 번호가 없는 경우
404 | `labelNum`을 주지 않았거나, 요청한 번호가 없는 경우
409 | 요청한 데이터가 이미 존재하는 경우
500 | 내부 서버 에러

- response
```
{ 
  success,
  message: 에러시에만 에러 메시지가 응답에 포함됨
}
```

### 라벨링 삭제
```http
POST /api/labelings/issue/:issueNum/label/:labelNum
```
- request data
```
{ }
```
- response status code

code | 설명
--- | ---
200 | 정상적으로 생성
404 | `issueNum`을 주지 않았거나, 요청한 번호가 없는 경우
404 | `labelNum`을 주지 않았거나, 요청한 번호가 없는 경우
404 | 요청한 데이터가 없는 경우
500 | 내부 서버 에러

- response
```
{ 
  success,
  message: 에러시에만 에러 메시지가 응답에 포함됨
}
```