API 명세
- zipCode -> hCode로 바꿀 필요가 있습니다. 
- 아이디 중복검사 API 
- 모집 목록 api 명세에 recruitId 추가
- 모집 정보를 반환해 줄 때 courseId만 받는 것보다 course 정보를 받아오는 게 더 좋을 것 같음
```json 
recruit : {
    recruitId: 1,
    courseId: 1
}
-> 
recruit : {
    recruitId: 1,
    course: {
        courseId: 1,
        path: []
        ...
    }
    ...
}
```