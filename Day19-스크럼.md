- J034
    - 응답 dto
- J171
    - 내 정보 페이지 API 마저 구현
    - 필터 오름차순 / 내림차순 구성
    - 필터 클릭시 요청 전송
- J182
    - 알림서버 구현
- J199
    - GET /check/auth
        - refreshToken이 있는가? -> true/false
        ```json
        {
            statusCode: 200,
            isExists: true/false
        }
        ```
    - 로그인 여부 확인 API 구현