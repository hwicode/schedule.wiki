## 로그인

#### OAuth2.0을 제공하는 서비스의 로그인 페이지 URL을 요청

**GET** &nbsp; /oauth2/{oauthProvider}/login

+ request
   + oauthProvider : GOOGLE

+ response
   + 200 OK

```json
{
    "loginUrl": "https://accounts.google.com/o/oauth2/auth?client_id=1029084464788-djecku9p399gj4jnk1ie9iolm55cq1kk.apps.googleusercontent.com&redirect_uri=http://localhost:3000/oauth2/GOOGLE/callback&response_type=code&scope=openid%20email%20profile"
}
```

<br><br>

#### OAuth2.0 code로 로그인 요청

**POST** &nbsp; /oauth2/{oauthProvider}/callback

+ request
   + oauthProvider : GOOGLE
   + query param : authorization code
       + code : WYKbrKP2VnZT1jQmVQsPuvhpRyDf4Db9J_4cFzYj7rgEF6ex9ym15mR4xTF1EAaez4fyIwo9dRkAAAF7qiJ20g

+ response
   + 200 OK
   + response header
      + Authorization 
         + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NjczNzIxLCJleHAiOjE3MTU2NzM3MzEsInVzZXJJZCI6MX0.YaDUCiuhTjfQhI1U9hp8vNP0CPddJTU1q8BDPnEdqRI
      + Set-Cookie
         + refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6InJlZnJlc2hUb2tlbiIsImlhdCI6MTcxNTY3MzcyMSwiZXhwIjoxNzE1NjczNzMxLCJ1c2VySWQiOjF9.ND2F31Xoga4LRAAc0aBXg8Texif6m-obZRqcKoyuywU; Path=/auth; Max-Age=10; Expires=Tue, 14 May 2024 08:02:12 GMT; HttpOnly; SameSite=Strict

<br><br>

#### refresh token을 통해 access token 재발급 요청

**POST** &nbsp; /auth/token

+ request
    + Cookie
       + refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6InJlZnJlc2hUb2tlbiIsImlhdCI6MTcxNTc1NjM1MiwiZXhwIjoxNzE1NzU2MzYyLCJ1c2VySWQiOjF9.VBX618_ReHihWCdCeKonJLHxJVnmAblAxWYk062j6Hk


+ response
   + 200 OK
   + response header
      + Authorization 
         + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NjczNzIxLCJleHAiOjE3MTU2NzM3MzEsInVzZXJJZCI6MX0.YaDUCiuhTjfQhI1U9hp8vNP0CPddJTU1q8BDPnEdqRI
      + Set-Cookie
         + refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6InJlZnJlc2hUb2tlbiIsImlhdCI6MTcxNTY3MzcyMSwiZXhwIjoxNzE1NjczNzMxLCJ1c2VySWQiOjF9.ND2F31Xoga4LRAAc0aBXg8Texif6m-obZRqcKoyuywU; Path=/auth; Max-Age=10; Expires=Tue, 14 May 2024 08:02:12 GMT; HttpOnly; SameSite=Strict

<br><br>

#### 로그아웃 요청

**POST** &nbsp; /auth/logout

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s
    + Cookie
       + refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6InJlZnJlc2hUb2tlbiIsImlhdCI6MTcxNTc1NjM1MiwiZXhwIjoxNzE1NzU2MzYyLCJ1c2VySWQiOjF9.VBX618_ReHihWCdCeKonJLHxJVnmAblAxWYk062j6Hk


+ response
   + 200 OK
   + response header
      + Set-Cookie
         + refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6InJlZnJlc2hUb2tlbiIsImlhdCI6MTcxNTc1Nzg5NiwiZXhwIjoxNzE1NzU3OTA2LCJ1c2VySWQiOjF9.hZ9KY0BsOpJTZSerakXC4sg0abMrl4dIiMzH3OUVqSQ; Path=/auth; Max-Age=0; Expires=Thu, 01 Jan 1970 00:00:00 GMT; HttpOnly; SameSite=Strict

<br><br>

## 캘린더

#### 캘린더에 이번 달을 추가하는 요청

**POST** &nbsp; /calendars

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "yearMonth": "2024-05"
}
```

+ response
   + 201 Created

```json
{
    "calendarId":2,
    "yearMonth":"2024-05"
}
```

<br><br>

#### 캘린더에 이번 달 목표를 추가하는 요청

**POST** &nbsp; /calendars/goals

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "goalName": "목표",
    "yearMonths": ["2024-05", "2024-06", "2024-07"]
}
```

+ response
   + 201 Created

```json
{
    "goalId":2,
    "goalName":"목표"
}
```

<br><br>