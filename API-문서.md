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
       + code=WYKbrKP2VnZT1jQmVQsPuvhpRyDf4Db9J_4cFzYj7rgEF6ex9ym15mR4xTF1EAaez4fyIwo9dRkAAAF7qiJ20g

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

+ 참고 : 프론트에 저장된 Access token을 따로 삭제해야 한다.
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

#### 캘린더를 조회하는 요청

**GET** &nbsp; /calendars

+ request
    + query param 
        + yearMonth=2024-05
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
{
    "id": 2,
    "yearAndMonth": "2024-05",
    "weeklyStudyDate": 5,
    "goalResponses": [
        {
            "id": 5,
            "name": "목표1",
            "goalStatus": "TODO",
            "subGoalResponses": [
                {
                    "id": 9,
                    "name": "서브 목표1",
                    "subGoalStatus": "TODO",
                    "goalId": 5
                },
                {
                    "id": 10,
                    "name": "서브 목표2",
                    "subGoalStatus": "TODO",
                    "goalId": 5
                }
            ]
        },
        {
            "id": 6,
            "name": "목표2",
            "goalStatus": "TODO",
            "subGoalResponses": []
        }
    ]
}
```

+ 필드에 올 수 있는 값
    + goalStatus : TODO, PROGRESS, DONE
    + subGoalStatus : TODO, DONE

<br><br>

#### 캘린더에 사용되는 계획표를 조회하는 요청

**GET** &nbsp; /dailyschedule/calendar/daily-todo-lists

+ request
    + query param 
        + yearMonth=2024-05
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "yearAndMonthAndDay": "2023-11-01",
        "totalDifficultyScore": 14,
        "todayDonePercent": 75,
        "emoji": "NOT_BAD",
        "mainTagName": "Java1"
    },
    {
        "id": 2,
        "yearAndMonthAndDay": "2023-11-02",
        "totalDifficultyScore": 12,
        "todayDonePercent": 65,
        "emoji": "NOT_BAD",
        "mainTagName": "Java2"
    },
    {
        "id": 3,
        "yearAndMonthAndDay": "2023-11-03",
        "totalDifficultyScore": 13,
        "todayDonePercent": 85,
        "emoji": "NOT_BAD",
        "mainTagName": "Java3"
    },
    {
        "id": 4,
        "yearAndMonthAndDay": "2023-11-04",
        "totalDifficultyScore": 12,
        "todayDonePercent": 100,
        "emoji": "NOT_BAD",
        "mainTagName": "Java4"
    }
]
```

+ 필드에 올 수 있는 값
    + emoji: GOOD, NOT_BAD, BAD

<br><br>

#### 이번 달 캘린더를 생성하는 요청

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

#### 캘린더에서 일주일 간 몇 일 공부하는 지를 변경하는 요청

**PATCH** &nbsp; /calendars/{calendarId}/weeklyStudyDate

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "yearMonth": "2024-05",
    "weeklyStudyDate": 6,
}
```

+ response
   + 200 OK

```json
{
    "calendarId":2,
    "weeklyStudyDate": 6
}
```

+ 필드에 올 수 있는 값
    + weeklyStudyDate: 0 ~ 7

<br><br>

## 캘린더-목표

#### 캘린더에 목표를 추가하는 요청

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

+ 필드에 올 수 있는 값
    + yearMonths: 목표를 추가할 수 있는 캘린더의 갯수는 한 번에 1 ~ 24개까지 가능하다. 

<br><br>

#### 목표의 기간을 추가하는 요청

**POST** &nbsp; /calendars/goals/{goalId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "yearMonths": ["2024-06", "2024-07"]
}
```

+ response
   + 200 OK

```json
{
    "goalId":2,
    "calendars": ["2024-06", "2024-07"]
}
```

+ 필드에 올 수 있는 값
    + yearMonths: 목표를 추가할 수 있는 캘린더의 갯수는 한 번에 1 ~ 24개까지 가능하다. 

<br><br>

#### 목표의 이름을 변경하는 요청

**PATCH** &nbsp; /calendars/{calendarId}/goals/{goalId}/name

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "goalName": "목표",
    "newGoalName": "새로운 목표",
    "yearMonth": "2024-05"
}
```

+ response
   + 200 OK

```json
{
    "calendarId":2,
    "newGoalName": "새로운 목표"
}
```

<br><br>

#### 목표의 진행 상태를 변경하는 요청

**PATCH** &nbsp; /goals/{goalId}/status

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "goalStatus": "DONE"
}
```

+ response
   + 200 Ok

```json
{
    "goalId":4,
    "goalStatus":"DONE"
}
```

+ 필드에 올 수 있는 값
    + goalStatus : TODO, PROGRESS, DONE

<br><br>

#### 목표를 삭제하는 요청

**DELETE** &nbsp; /goals/{goalId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 목표에 서브 목표를 추가하는 요청

**POST** &nbsp; /goals/{goalId}/sub-goals

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subGoalName": "서브 목표"
}
```

+ response
   + 201 Created

```json
{
    "subGoalId":7,
    "subGoalName": "서브 목표"
}
```

<br><br>

#### 서브 목표의 이름을 변경하는 요청

**PATCH** &nbsp; /goals/{goalId}/sub-goals/{subGoalId}/name

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subGoalName": "서브 목표",
    "newSubGoalName":"새로운 서브 목표"
}
```

+ response
   + 200 Ok

```json
{
    "goalId":4,
    "newSubGoalName":"새로운 서브 목표"
}
```

<br><br>

#### 서브 목표의 진행 상태를 변경하는 요청

**PATCH** &nbsp; /goals/{goalId}/sub-goals/{subGoalId}/status

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subGoalName": "서브 목표",
    "subGoalStatus": "DONE"
}
```

+ response
   + 200 Ok

```json
{
    "subGoalName": "서브 목표",
    "modifiedGoalStatus": "PROGRESS",
    "modifiedSubGoalStatus": "DONE"
}
```

+ 필드에 올 수 있는 값
    + goalStatus : TODO, PROGRESS, DONE
    + subGoalStatus : TODO, DONE

<br><br>


#### 서브 목표를 삭제하는 요청

**DELETE** &nbsp; /goals/{goalId}/sub-goals

+ request
    + query param 
        + subGoalName=서브 목표
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

## 계획표

#### 계획표를 조회하는 요청

**GET** &nbsp; /dailyschedule/daily-todo-lists

+ request
    + query param 
        + date=2023-11-01
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
{
    "id": 1,
    "yearAndMonthAndDay": "2023-11-01",
    "totalDifficultyScore": 14,
    "todayDonePercent": 75,
    "totalLearningTime": 680,
    "emoji": "NOT_BAD",
    "mainTagName": "Java1",
    "review": null,
    "taskQueryResponses": []
}
```

+ 필드에 올 수 있는 값
    + emoji: GOOD, NOT_BAD, BAD
    + review: null 또는 문자열

<br><br>

#### 오늘의 계획표를 생성하는 요청

**POST** &nbsp; /daily-todo-lists

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "date": "2024-05-17"
}
```

+ response
   + 201 Created

```json
{
    "id": 18,
    "yearAndMonthAndDay": "2024-05-17",
    "totalDifficultyScore": 0,
    "todayDonePercent": 0,
    "totalLearningTime": 0,
    "emoji": "NOT_BAD",
    "mainTagName": null,
    "review": null,
    "taskQueryResponses": []
}
```

+ 필드에 올 수 있는 값
    + emoji: GOOD, NOT_BAD, BAD
    + review: null 또는 문자열

<br><br>

#### 계획표의 정보를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/information

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "review": null,
    "emoji": "GOOD",
}
```

+ response
   + 200 OK

```json
{
    "dailyToDoListId":18,
    "modifiedReview":null,
    "modifiedEmoji":"GOOD"
}
```

+ 필드에 올 수 있는 값
    + emoji: GOOD, NOT_BAD, BAD
    + review: null 또는 문자열

<br><br>

## 계획표-과제

#### 계획표에 과제를 추가하는 요청

**POST** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{   
    "dailyToDoListId": 18,
    "taskName": "과제",
    "difficulty": "NORMAL",
    "priority": "SECOND",
    "importance": "SECOND"
}
```

+ response
   + 201 Created

```json
{
    "taskId": 7,
    "taskName": "과제"
}
```

+ 필드에 올 수 있는 값
    + difficulty: EASY, NORMAL, HARD
    + importance: FIRST, SECOND, THIRD
    + priority: FIRST, SECOND, THIRD

<br><br>

#### 과제를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}

+ request
    + query param 
        + taskName=과제
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 과제의 상태를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/status

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "taskName": "과제",
    "taskStatus": "PROGRESS"
}
```

+ response
   + 200 OK

```json
{
    "taskName": "과제",
    "modifiedTaskStatus": "PROGRESS"
}
```

+ 필드에 올 수 있는 값
    + taskStatus: TODO, PROGRESS, DONE

<br><br>

#### 과제의 어려움 점수를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/difficulty

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "taskName": "과제",
    "difficulty": "HARD"
}
```

+ response
   + 200 OK

```json
{
    "taskName": "과제",
    "modifiedDifficulty": "HARD"
}
```

+ 필드에 올 수 있는 값
    + difficulty: EASY, NORMAL, HARD

<br><br>

#### 과제의 이름을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/name

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "taskName": "과제",
    "newTaskName": "새로운 과제"
}
```

+ response
   + 200 OK

```json
{
    "dailyToDoListId": 18,
    "newTaskName": "새로운 과제"
}
```

<br><br>

#### 과제의 정보를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/tasks/{taskId}/information

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "priority": "SECOND",
    "importance": "THIRD",
}
```

+ response
   + 200 OK

```json
{
    "taskId":7,
    "modifiedPriority":"SECOND",
    "modifiedImportance":"THIRD"
}
```

+ 필드에 올 수 있는 값
    + priority: FIRST, SECOND, THIRD
    + importance: FIRST, SECOND, THIRD

<br><br>

#### 과제에 서브 과제를 추가하는 요청

**POST** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/subtasks

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "taskName": "과제", 
    "subTaskName": "서브 과제"
}
```

+ response
   + 201 Created

```json
{
    "subTaskId": 6,
    "subTaskName": "서브 과제"
}
```

<br><br>

#### 서브 과제를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/subtasks/{subTaskId}

+ request
    + query param 
        + taskName=과제
        + subTaskName=서브 과제
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 서브 과제의 상태를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-todo-lists/{dailyToDoListId}/tasks/{taskId}/subtasks/{subTaskId}/status

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "taskName": "과제",
    "subTaskName": "서브 과제",
    "subTaskStatus": "PROGRESS"
}
```

+ response
   + 200 OK

```json
{
    "taskName": "과제",
    "modifiedTaskStatus": "PROGRESS",
    "modifiedSubTaskStatus": "PROGRESS"
}
```

+ 필드에 올 수 있는 값
    + taskStatus: TODO, PROGRESS, DONE
    + subTaskStatus: TODO, PROGRESS, DONE

<br><br>

#### 서브 과제의 이름을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/tasks/{taskId}/subtasks/{subTaskId}/name

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subTaskName": "서브 과제",
    "newSubTaskName": "새로운 서브 과제",
}
```

+ response
   + 200 OK

```json
{
    "taskId": 7,
    "newSubTaskName": "새로운 서브 과제",
}
```

<br><br>

## 복습 주기

#### 복습 주기를 조회하는 요청

**GET** &nbsp; /dailyschedule/review-cycles

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "name": "복습 주기 1번",
        "reviewCycleDates": [1, 4, 7, 10, 12]
    },
    {
        "id": 2,
        "name": "복습 주기 2번",
        "reviewCycleDates": [1, 4, 7, 10, 12]
    }
]
```

+ 필드에 올 수 있는 값
    + reviewCycleDates: 복습 주기의 날짜는 1 ~ 60까지 가능하다. (리스트의 크기도 1 ~60까지 가능)

<br><br>

#### 복습 주기를 추가하는 요청

**POST** &nbsp; /dailyschedule/review-cycles

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{   
    "reviewCycleName": "복습 주기 3번",
    "cycle": [1, 5, 10]
}
```

+ response
   + 201 Created

```json
{
    "reviewCycleId": 3,
    "reviewCycleName": "복습 주기 3번",
    "cycle": [1, 5, 10]
}
```

+ 필드에 올 수 있는 값
    + cycle: 복습 주기의 날짜는 1 ~ 60까지 가능하다. (리스트의 크기도 1 ~60까지 가능)

<br><br>

#### 복습 주기의 이름을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/review-cycles/{reviewCycleId}/name

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "newreviewCycleName": "새로운 복습 주기",
}
```

+ response
   + 200 OK

```json
{
    "reviewCycleId": 3,
    "newreviewCycleName": "새로운 복습 주기"
}
```

<br><br>

#### 복습 주기의 주기를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/review-cycles/{reviewCycleId}/cycle

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "cycle": [1, 5, 10, 14]
}
```

+ response
   + 200 OK

```json
{
    "reviewCycleId": 3,
    "cycle": [1, 5, 10, 14]
}
```

+ 필드에 올 수 있는 값
    + cycle: 복습 주기의 날짜는 1 ~ 60까지 가능하다. (리스트의 크기도 1 ~60까지 가능)

<br><br>

#### 복습 주기를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/review-cycles/{reviewCycleId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 복습할 과제를 추가하는 요청

**POST** &nbsp; /dailyschedule/tasks/{taskId}/review

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{   
    "reviewCycleId": 3,
    "startDate": "2024-05-18"
}
```

+ response
   + 201 Created

```json
{
    "taskId": 7
}
```

<br><br>

#### 과제의 복습을 취소하는 요청

**DELETE** &nbsp; /dailyschedule/tasks/{taskId}/review

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

## 계획표-태그

#### 계획표의 태그들을 조회하는 요청

**GET** &nbsp; /dailyschedule/daily-tag-lists

+ request
    + query param 
        + date=2024-05-18
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 2,
        "name": "Java" 
    },
    {
        "id": 3,
        "name": "Spring"
    }
]
```

<br><br>

#### 계획표에 태그를 추가하는 요청

**POST** &nbsp; /dailyschedule/daily-tag-lists/{dailyTagListId}/tags

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{   
    "tagId": 4,
}
```

+ response
   + 201 Created

```json
{
    "dailyTagListId" :18,
    "tagId":4
}
```

<br><br>

#### 계획표에 태그를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/daily-tag-lists/{dailyTagListId}/tags/{tagId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 계획표의 메인 태그를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/daily-tag-lists/{dailyTagListId}/tags/{tagId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "dailyTagListId": 18,
    "tagId": 2,
    "mainTagName": "Java"
}
```

+ response
   + 200 OK

```json
{
    "dailyTagListId": 18,
    "tagId": 2,
    "mainTagName": "Java"
}
```

<br><br>

## 계획표-메모

#### 계획표의 메모들을 조회하는 요청

**GET** &nbsp; /dailyschedule/daily-tag-lists/{dailyTagListId}/memos

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "text": "ifnsifejsmfkdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjwqndjidsokfmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwww;j;j;wwwwwwwwwwwwwwwwwdn",
        "userId": 1,
        "memoTagQueryResponses": [
            {
                "tagId": 1,
                "tagName": "태그",
                "memoId": 1
            }
        ]
    },
    {
        "id": 2,
        "text": "ifnsifejsmfkdsmdkwnjdsmdkwndjdsmdmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwdn",
        "userId": 1,
        "memoTagQueryResponses": [
            {
                "tagId": 1,
                "tagName": "태그",
                "memoId": 2
            }
        ]
    },
    {
        "id": 3,
        "text": "ifnsifejsmfkdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndwwwwwdn",
        "userId": 1,
        "memoTagQueryResponses": []
    }
]
```

<br><br>

#### 계획표에 메모를 추가하는 요청

**POST** &nbsp; /dailyschedule/memos

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{   
    "dailyTagListId": 18,
    "text": "텍스트"
}
```

+ response
   + 201 Created

```json
{
    "dailyTagListId": 18,
    "memoId": 23,
    "text": "텍스트"
}
```

<br><br>

#### 메모의 텍스트를 변경하는 요청

**PATCH** &nbsp; /dailyschedule/memos/{memoId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "newText": "새로운 텍스트"
}
```

+ response
   + 200 OK

```json
{
    "memoId": 23,
    "newText": "새로운 텍스트"
}
```

<br><br>

#### 메모에 태그들을 추가하는 요청

**POST** &nbsp; /dailyschedule/memos/{memoId}/tags

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "tagIds": [2, 4]
}
```

+ response
   + 201 Created

```json
{
    "memoId": 23,
    "tagIds": [2, 4]
}
```

+ 필드에 올 수 있는 값
    + tagIds: 메모에 추가할 수 있는 태그의 갯수는 한 번에 1 ~ 10개까지 가능하다. 

<br><br>

#### 메모를 추가할 때, 태그들과 같이 추가하는 요청

**POST** &nbsp; /dailyschedule/memos/tags

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "dailyTagListId": 18,
    "text": "텍스트",
    "tagIds": [2, 4]
}
```

+ response
   + 201 Created

```json
{
    "dailyTagListId": 18,
    "memoId": 23,
    "text": "텍스트",
    "tagIds": [2, 4]
}
```

+ 필드에 올 수 있는 값
    + tagIds: 메모에 추가할 수 있는 태그의 갯수는 한 번에 1 ~ 10개까지 가능하다. 

<br><br>

#### 메모에 태그를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/memos/{memoId}/tags/{tagId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 계획표에 메모를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/memos/{memoId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

## 태그

#### 태그를 추가하는 요청

**POST** &nbsp; /dailyschedule/tags

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "tagName": "태그 이름",
}
```

+ response
   + 201 Created

```json
{    
    "tagId": 10,
    "tagName": "태그 이름"
}
```

<br><br>

#### 태그의 이름을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/tags/{tagId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "newTagName": "새로운 태그 이름"
}
```

+ response
   + 200 OK

```json
{
    "tagId": 10,
    "newTagName": "새로운 태그 이름"
}
```

<br><br>

#### 태그를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/tags/{tagId}

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 전체 태그를 조회하는 요청

**GET** &nbsp; /search/memos

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "name": "태그"
    },
    {
        "id": 2,
        "name": "Java"
    },
    {
        "id": 3,
        "name": "Spring"
    }
]
```

<br><br>

## 태그-검색

#### 특정 태그를 가진 계획표를 검색하는 요청

**GET** &nbsp; /search/daily-tag-lists

+ request
    + query param 
        + tagId=1
        + lastDailyTagListId=7
            + lastDailyTagListId가 없는 경우에는 첫 번째 페이지 요청
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 6,
        "yearAndMonthAndDay": "2023-11-06",
        "mainTagName": "Java6",
        "userId": 1
    },
    {
        "id": 5,
        "yearAndMonthAndDay": "2023-11-05",
        "mainTagName": "Java5",
        "userId": 1
    },
    {
        "id": 4,
        "yearAndMonthAndDay": "2023-11-04",
        "mainTagName": "Java4",
        "userId": 1
    },
    {
        "id": 3,
        "yearAndMonthAndDay": "2023-11-03",
        "mainTagName": "Java3",
        "userId": 1
    },
    {
        "id": 2,
        "yearAndMonthAndDay": "2023-11-02",
        "mainTagName": "Java2",
        "userId": 1
    },
    {
        "id": 1,
        "yearAndMonthAndDay": "2023-11-01",
        "mainTagName": "Java1",
        "userId": 1
    }
]
```

+ 한 페이지에는 최대 10개의 계획표가 존재한다.

<br><br>

#### 특정 태그를 가진 메모를 검색하는 요청

**GET** &nbsp; /search/memos

+ request
    + query param 
        + tagId=1
        + lastMemoId=13
            + lastMemoId가 없는 경우에는 첫 번째 페이지 요청
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 12,
        "text": "Java3",
        "userId": 1
    },
    {
        "id": 11,
        "text": "Java2",
        "userId": 1
    },
    {
        "id": 10,
        "text": "Java1",
        "userId": 1
    },
    {
        "id": 9,
        "text": "wwwwkkk'wwwwdn",
        "userId": 1
    },
    {
        "id": 8,
        "text": "ifnakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwkkk'wwwwdn",
        "userId": 1
    },
    {
        "id": 7,
        "text": "ifnsifejsmfkdsmdndjdsmdkwndwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjwqndjidsokfmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwkkk'wwwwdn",
        "userId": 1
    },
    {
        "id": 6,
        "text": "ifnsifejsmfkdsmdndjdsmdkwndjdsdjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjwqndjidsokfmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwkkk'wwwwdn",
        "userId": 1
    },
    {
        "id": 5,
        "text": "ifnsifejsmfkdsmdndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjwqndjidsokfmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwkkk'wwwwdn",
        "userId": 1
    },
    {
        "id": 4,
        "text": "ifnsifejsmfkdsmdkwndjdsmdkwndjdsmdkwndsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndkwndjdsmdkwndjdsmdkwndjwqndjidsokfmdskfmakdnwqiwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwdn",
        "userId": 1
    },
    {
        "id": 3,
        "text": "ifnsifejsmfkdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndjdsmdkwndwwwwwdn",
        "userId": 1
    }
]
```

+ 한 페이지에는 최대 10개의 메모가 존재한다.

<br><br>

#### 태그로 검색할 때, 검색어 자동 완성 기능 요청

**GET** &nbsp; /search/tags

+ request
    + query param 
        + nameKeyword=태
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "name": "태그"
    },
    {
        "id": 6,
        "name": "태그2"
    },
    {
        "id": 7,
        "name": "태그3"
    },
    {
        "id": 8,
        "name": "태그4"
    },
    {
        "id": 9,
        "name": "태그5"
    }
]
```

<br><br>

## 타임 테이블

#### 계획표의 타임 테이블을 조회하는 요청

**GET** &nbsp; /dailyschedule/timetables

+ request
    + query param 
        + date=2023-11-30
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 200 OK

```json
[
    {
        "id": 1,
        "startTime": "2023-11-30T13:00:10",
        "endTime": "2023-11-30T13:40:38",
        "subject": null,
        "taskId": 1,
        "subTaskId": null
    },
    {
        "id": 2,
        "startTime": "2023-11-30T14:00:10",
        "endTime": "2023-11-30T14:40:38",
        "subject": null,
        "taskId": null,
        "subTaskId": 1
    },
    {
        "id": 3,
        "startTime": "2023-11-30T15:00:10",
        "endTime": "2023-11-30T15:40:38",
        "subject": "rkskek=====",
        "taskId": null,
        "subTaskId": null
    }
]
```

<br><br>

#### 학습 시간을 추가하는 요청

**POST** &nbsp; /dailyschedule/timetables/{timeTableId}/learning-times

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "startTime": "2023-11-30T15:00:10"
}
```

+ response
   + 201 Created

```json
{    
    "learningTimeId": 9,
    "startTime": "2023-11-30T15:00:10"
}
```

<br><br>

#### 학습의 시작 시간을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/timetables/{timeTableId}/learning-times/{learningTimeId}/start-time

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "startTime": "2023-11-30T15:00:10",
    "newStartTime": "2023-11-30T14:00:10"
}
```

+ response
   + 200 OK

```json
{
    "newStartTime": "2023-11-30T14:00:10"
}
```

<br><br>

#### 학습의 종료 시간을 변경하는 요청

**PATCH** &nbsp; /dailyschedule/timetables/{timeTableId}/learning-times/{learningTimeId}/end-time

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "startTime": "2023-11-30T15:00:10",
    "endTime": "2023-11-30T16:00:10"
}
```

+ response
   + 200 OK

```json
{
    "endTime": "2023-11-30T16:00:10"
}
```

<br><br>

#### 학습 시간을 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/timetables/{timeTableId}/learning-times/{learningTimeId}

+ request
    + query param 
        + startTime=2023-11-30T15:00:10
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>

#### 학습 주제를 직접 입력해서 변경하는 요청

**PATCH** &nbsp; /dailyschedule/learning-times/{learningTimeId}/subject

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "newSubject": "새로운 주제"
}
```

+ response
   + 200 OK

```json
{
    "learningTimeId": 10,
    "newSubject": "새로운 주제"
}
```

<br><br>

#### 학습 주제를 특정 과제로 변경하는 요청

**PATCH** &nbsp; /dailyschedule/learning-times/{learningTimeId}/subject-of-task

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subjectOfTaskId": 7
}
```

+ response
   + 200 OK

```json
{
    "learningTimeId": 10,
    "newSubject": "과제"
}
```

<br><br>

#### 학습 주제를 특정 서브 과제로 변경하는 요청

**PATCH** &nbsp; /dailyschedule/learning-times/{learningTimeId}/subject-of-subtask

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

```json
{
    "subjectOfSubTaskId": 6
}
```

+ response
   + 200 OK

```json
{
    "learningTimeId": 10,
    "newSubject": "서브 과제"
}
```

<br><br>

#### 학습 주제를 삭제하는 요청

**DELETE** &nbsp; /dailyschedule/learning-times/{learningTimeId}/subject

+ request
    + Authorization 
        + Bearer eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJtZSIsInN1YiI6ImFjY2Vzc1Rva2VuIiwiaWF0IjoxNzE1NzU3ODk2LCJleHAiOjE3MTU3NTc5MDYsInVzZXJJZCI6MX0.2sjqSDrakjcppj7twOBIQqq4koXJkGa7QXEUqAjYT7s

+ response
   + 204 No Content

<br><br>