### 회원가입 API
`POST /job/signup`

#### req
```json
    {
        "userId": "아이디",
        "userEmail": "abcd@naver.com"
    }
```
---
#### res
- 회원 가입 성공 시
```json
    {
        "statusCode": 201,
    }
```
- 회원 가입 실패 시
```json
    {
        "statusCode": 500,
    }
```

### 모집 등록 API
`POST /job/recruit`
#### req
```json
{
    "recruitId": 2,
    "userId": "June1010", // 실제 유저 id
    "userEmail": "tjrwns1010@naver.com", // 유저 이메일
    "title": "같이 달릴 사람 구합니다~",
    "hDong": {
                "name": "잠실동",
           },
    "startTime": "2022-11-21T08:55:33.171Z",
    "pathLength": 708,
}
```
---
#### res
- 모집 등록 성공 시
```json
    {
        "statusCode": 201,
    }
```
- 모집 등록 실패 시
```json
    {
        "statusCode": 500,
    }
```
### 모집 취소 API
`POST /job/recruit/cancel`
#### req
```json
{
    "userEmailList" : [{ "userId": "아이디", "userEmail": "asdfa@naver.com" }, ... ],
    "recruitId": 2,
    "title": "같이 달릴 사람 구합니다~",
    "hDong": {
                "name": "잠실동",
           },
    "startTime": "2022-11-21T08:55:33.171Z",
    "pathLength": 708,
}
```
---
#### res
- 모집 취소 성공 시
```json
    {
        "statusCode": 201,
    }
```
- 모집 취소 실패 시
```json
    {
        "statusCode": 500,
    }
```

### 모집 참여 API
`POST /job/recruit/join`
#### req
```json
{
    "recruitId": 2,
    "userEmail": "123123@naver.com",
    "userId": "pushedrumex"
    "title": "같이 달릴 사람 구합니다~",
    "hDong": {
                "name": "잠실동",
           },
    "startTime": "2022-11-21T08:55:33.171Z",
    "pathLength": 708,
}
```
---
#### res
- 모집 참여 성공 시
```json
    {
        "statusCode": 201,
    }
```
- 모집 참여 실패 시
```json
    {
        "statusCode": 500,
    }
```

### 모집 참여 취소 API
`DELETE /job/recuit/:id/join`
#### req
```json
{
    "userId": "아이디",
    "userEmail": "asdfa@naver.com",
    "recruitId": 2,
    "title": "같이 달릴 사람 구합니다~",
    "hDong": {
                "name": "잠실동",
           },
    "startTime": "2022-11-21T08:55:33.171Z",
    "pathLength": 708,
}
```
---
#### res
- 모집 참여 취소 성공 시
```json
    {
        "statusCode": 201,
    }
```
- 모집 참여 취소 실패 시
```json
    {
        "statusCode": 500,
    }
```