### 회원가입 API
`POST /job/signup`

### 시기
딜레이 없이 회원가입하자마자 바로 (to: 회원가입한 유저)

#### req
```json
    {
        "id": "아이디",
        "email": "abcd@naver.com"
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

### 시기
1. 모집 등록하자마자 딜레이 없이 바로 (to: 게시자)
2. 모집 출발 30분전 딜레이 있이 (to: 게시자)
3. 만약 출발시간이 30분도 안남았다면 딜레이 없이 바로 (to: 게시자)

#### req
```json
{
    "recruitId": 2,
    "author": {
        "id": "pushedrumex", 
        "email": "abcd1234@naver.com"
    },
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
`POST /job/recruit/delete`

### 시기
1. 게시자가 모집 취소를 하자마자 딜레이 없이 바로 (to: 게시자 + 참여한 모든 유저)
2. job 취소 여러개
#### req
```json
{
    "recruitId": 2,
    "users" : [
        {
            "id": "아이디", 
            "email": "asdfa@naver.com" 
        },
 ... ],
    "author": {
        "id": "June1010",
        "email": "tjrwns1010@naver.com",
    }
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
`POST /job/join`

### 시기
1. 사용자가 참가 신청 누르자마자 딜레이 없이 바로 (to: 참가자)
2. 사용자가 참가 신청 누르자마자 딜레이 없이 바로 (to: 게시자)
2. 모집 출발 30분전 딜레이 있이 (to: 참가자)
3. 만약 참가 신청한 모집이 30분도 안남았으면 딜레이 없이 바로 (to: 참가자)


#### req
```json
{
    "recruitId": 2,
    "user": {
        "email": "123123@naver.com",
        "id": "pushedrumex"
    },
    "author": {
        "email": "june1010@naver.com",
        "id": "June1010" 
    }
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
`POST /job/join/delete`

### 시기
1. 참여자에게 참여 취소 완료 딜레이 없이 바로 (to: 참여자)
2. 게시자에게 참여 취소 내역 딜레이 없이 바로 (to: 게시자)
3. job 지워줘야 함 (참여자 jobid 한개)

#### req
```json
{
    "recruitId": 2,
    "user": {
        "email": "123123@naver.com",
        "id": "pushedrumex"
    },
    "author": {
        "id": "pushedrumex", 
        "email": "abcd1234@naver.com"
    },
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