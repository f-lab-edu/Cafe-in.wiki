# User
------
### 로그인
1. success<br>
- request<br>
```css
 POST /users/login HTTP/1.1 
 Content-Type: application/json 
 Content-Length: 49 
 Host:localhost:8080
 {"email":"email@email.com","password":"password"}
```
- response<br>
```json
 HTTP/1.1 200 OK
``` 
2. Fail : 존재하지 않는 이메일입니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 95

{"timestamp":"2023-02-20T01:36:15.687055","status":404,"errorMessage":"Select not found user."}
```
3. Fail : 비밀번호가 일치하지 않습니다.<br>
- response<br>
```json
"HTTP/1.1 400 Bad Request
Content-Type: application/json
Content-Length: 98

{"timestamp":"2022-01-20T01:36:15.497541","status":400,"errorMessage":"Your password is invalid."}
```
### 회원 가입
1. success<br>
- request<br>
```css
"POST /users  HTTP/1.1
Content-Type: application/json
Content-Length: 87
Host: localhost:8080

{"email":"email@email.com","password":"1234","nickName":"카페조아"}
```
- response<br>
```json
HTTP/1.1 201 Created
```
2. Fail: 중복된 이메일입니다.<br>
- response<br>
```json
HTTP/1.1 409 Conflict
Content-Type: application/json
Content-Length: 99

{"timestamp":"2023-02-20T01:36:15.618566","status":409,"errorMessage":"This email already exists."}
```
3. Fail: 탈퇴한 회원은 3 일간 가입이 불가 합니다.<br>
- response<br>
```json
HTTP/1.1 406 Conflict
Content-Type: application/json
Content-Length: 99

{"timestamp":"2023-02-20T01:36:15.618566","status":409,"errorMessage":"Rejected members will not be able to sign up for 3 days."}
```
### 로그인 정보 분실
1. success<br>
- request<br>
```css
GET /users/forgot HTTP/1.1Content-Type: application/json
Content-Length: 49
Host: localhost:8080
{ "email" : "user1" , " nickName" : " 카페조아" }
```
- response<br>
```json
HTTP/1.1 200 OK
```
### 비밀번호 변경
1. success<br>
- request<br>
```css
PUT /users/forgot/change  HTTP/1.1
Content-Type: application/json
Content-Length: 49
Host: localhost:8080

{"password": "1234"}
```
- response<br>
```json
HTTP/1.1 200 OK
```
### 회원 정보 수정
1. success<br>
- request<br>
```css
GET /users   HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 500

{"point": "2000",
"list":[{
 "date" : "2023.02.18","cafeName":"스타리버그스","drink" : "아메리카노" , "count" : 2 , "money": 20000 ,"table" :  "No.15" , "time":"12:00"},{"date":"2023.02.01","cafeName":"할리스" ,"drink":"카페라떼","count":3,"money":30000,"table":"No.12","time":"14:00}
]}
```
### 회원 탈퇴
1. success<br>
- request<br>
```css
DELETE /users   HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
DELETE /users   HTTP/1.1
Host: localhost:8080
```
# Cafe
----
### 카페 조회
1. success<br>
- request<br>
```css
GET /cafes?page=1
HTTP/1.1 Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 256

{"totalCount":3,
"list":[{
"cafeId":1,"title":"카페 1","address":"마포구"},
{"cafeId":2,"title":"카페 2","address":"종로구"},
{"cafeId":3,"title":"카페 3","address":"일산동구"}
]}
```
### 카페 상세 조회
1. success<br>
- request<br>
```css
GET /cafes/{index}/ HTTP/1.1
Accept: application/json 
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 200 OK
Content-Type: application/json 
Content-Length: 249 
{"cafeId":1,"title":"카페 1","address":"마포구","thumbnail":"썸네일","useCount":1000,"table":
[
{"id":1,"number":1,"capacity":1,"currentUse":false},{"id":2,"number":2,"capacity":4,"currentUse":true}
]}
```
2. Fail : 존재하지 않는  카페입니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 101

{"timestamp":"2023-01-20T01:36:18.940269","status":404,"errorMessage":"Select not found cafe."}
```
### 카페 추가  
1. success<br>
- request<br>
```css
POST /cafes HTTP/1.1
Content-Type: application/json
Content-Length: 43
Host: localhost:8080

{"cafeId":2,"title":"카페 2","address":"종로구","tel":"02-1123-3215"}
```
- response<br>
```json
HTTP/1.1 201 Created
```
2. Fail : 중복된 cafe가 존재합니다.<br>
- response<br>
```json
HTTP/1.1 409 Conflict 
Content-Type: application/json 
Content-Length: 104 
{"timestamp":"2023-02-20T01:36:18.72666","status":409,"errorMessage":"This cafe number already exists."}
```
### 카페 수정
1. success<br>
- request<br>
```css
PUT /cafes/{cafeId} HTTP/1.1 
Content-Type: application/json 
Content-Length: 43 
Host: localhost:8080 
{"cafeId:"1","title":"카페 2","address":"종로구","tel":"02-1123-3215"}
```
- response<br>
```json
HTTP/1.1 200 OK
```
2. Fail : 중복된 cafe가 존재합니다.<br>
- response<br>
```json
HTTP/1.1 409 Conflict 
Content-Type: application/json 
Content-Length: 105 
{"timestamp":"2023-02-28T01:36:18.033113","status":409,"errorMessage":"This cafe number already exists."}
```
### 카페 삭제  
1. success<br>
- request<br>
```css
DELETE /cafes/{cafeId} HTTP/1.1 
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 204 No Content
```
2. Fail : 삭제하려는 카페에 등록된 예약이 존재합니다.<br>
- response<br>
```json
HTTP/1.1 409 Conflict
Content-Type: application/json
Content-Length: 106

{"timestamp":"2023-02-28T01:36:17.91926","status":409,"errorMessage":"A reservation exists at that time."}
```
### 카페 시간/자리 예약
1. success<br>
- request<br>
```css
POST /cafes/{index}/reservations  HTTP/1.1 
Content-Type: application/json
Content-Length: 63
Host: localhost:8080

{"useTime":"2023-02-28 12:00","table":"A-1"}
```
- response<br>
```json
HTTP/1.1 201 Created
```
2. Fail : 이미 예약이 존재합니다 .<br>
- response<br>
```json
HTTP/1.1 409 Conflict 
Content-Type: application/json 
Content-Length: 109 
{"timestamp":"2023-02-20T01:36:18.90363","status":409,"errorMessage":"This Reservation Time already exists."}
```
3. Fail :  잘못된 이용 시간을 입력했습니다.<br>
- response<br>
```json
HTTP/1.1 400 Bad Request 
Content-Type: application/json 
Content-Length: 114 
{"timestamp":"2023-02-20T01:36:18.830973","status":400,"errorMessage":"Please check your reservation time again."}
```
4. Fail :  테이블 데이터가 존재하지 않습니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 99

{"timestamp":"2023-02-20T01:36:18.868775","status":404,"errorMessage":"Select not found  table"}
````
### 카페 메뉴 주문
1. success<br>
- request<br>
```css
POST  /cafes/{index}/reservations/menu   HTTP/1.1
Content-Type: application/json
Content-Length: 63
Host: localhost:8080

{"drink":"운명의 아이스 아메리카노 ","cut":"2"}
```
- response<br>
```json
HTTP/1.1 202 Created
```
2. Fail : 음료 데이터가 존재하지 않습니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 101

{"timestamp":"2022-01-20T01:36:18.868775","status":404,"errorMessage":"Select not found  drink"}
```
### 음료 결제
1. success<br>
- request<br>
```css
POST  /cafes/{index}/reservations/menu/payment   HTTP/1.1
Content-Type: application/json
Content-Length: 63
Host: localhost:8080
{ "cardNo:"1234567" ,"cvc":"525",amount:10000,"vat": null}//
```
- response<br>
```json
HTTP/1.1 201 Created
```
### 예약 완료
1. success<br>
- request<br>
```css
GET  /cafes/{index}/order   HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 351

{"orderNo":002,"date" : "2023.02.18" ,"cafeName":"스타리버그스","drink" : "아메리카노" , "count" : "2" , "money": " 20000" ,"table" :  "No.15" , "time":"12:00"}
```
### 예약 취소
1. success<br>
- request<br>
```css
DELETE /cafes/{index}/order  HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 204 No Content
```
2. Fail : 존재하지 않는 예약입니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 101

{"timestamp":"2023-02-20T01:36:18.539351","status":404,"errorMessage":"Select not found reservation"}
```
3. Fail :30분전에는 예약을 취소 할수 없습니다.<br>
- response<br>
```json
HTTP/1.1 400 Bad Request
Content-Type: application/json
Content-Length: 117

{"timestamp":"2023-02-20T01:36:18.567295","status":400,"errorMessage":"Reservations can not be canceled 30 minutes."}
```
### 리뷰 조회
1. success<br>
- request<br>
```css
GET /cafes/{index}/reviews?page=1  HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 351

{"totalCount":3,"list":
[
{"id":1,"nickName":"유저 1","description":"설명 1","like":1,"createdAt":"2023-02-20T01:36:18.149598"},{"id":2,"nickName":"유저 2","description":"설명 2","score":0,"createdAt":"2023-02-20T01:36:18.14966"},{"id":3,"nickName":"유저 3","description":"설명 3","score"1,"createdAt":"2023-02-20T01:36:18.149685"}
]}
```
2. Fail :리뷰 (데이터) 가 없습니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 100

{"timestamp":"2023-02-20T01:36:18.567295","status":400,"errorMessage":"There are no reviews for this cafe."}
```
### 리뷰 등록
1. success<br>
- request<br>
```css
POST /cafes/{index}/reviews   HTTP/1.1
Content-Type: application/json
Content-Length: 38
Host: localhost:8080

{"description":"설명 1","like":1}
```
- response<br>
```json
HTTP/1.1 201 Created
```
### 리뷰 수정
1. success<br>
- request<br>
```css
PUT /cafes/{index}/reviews/{reviewsId} HTTP/1.1
Content-Type: application/json
Content-Length: 38
Host: localhost:8080

{"description":"설명 1","like":0}
```
- response<br>
```json
HTTP/1.1 200 OK
```
2. Fail :존재하지 않는 리뷰입니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 96

{"timestamp":"2022-01-20T01:36:18.794457","status":404,"errorMessage":"Select not found review"}
```
### 리뷰 삭제
1. success<br>
- request<br>
```css
DELETE /cafes/{index}/reviews/{reviewsId} HTTP/1.1
Host: localhost:8080
```
- response<br>
```json
HTTP/1.1 204 No Content
```
2. Fail :존재하지 않는 리뷰입니다.<br>
- response<br>
```json
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 96

{"timestamp":"2023-02-20T01:36:18.115967","status":404,"errorMessage":"Select not found review"}
```
















