# 긴급공지
- 브랜치 명명 컨벤션: 케밥 케이스로 통일 어길시 커피
    1. feat/MainPage
    2. feat/mainPage
    3. feat/main-page V


# 스크럼 안건
- PR 컨플릭트 처리
- 검색 & 필터 API 협의 내용
    - 검색 스트링은 query?로 전달
    - 몇시간 이내(필터)는 time?으로 전달
    - 나로부터 해당 모집글의 지역 사이 거리가 몇키로 이내(필터)는 dist?로 전달 (보류)
    - 총 코스 길이가 몇 키로부터 몇키로 인지를 maxLen, minLen?으로 전달 (프론트에서 m로 애초에 환산해서 박아주기)
    - 페이지네이션 
        - page? (default 1)
        - pageSize? (default 10)
    - 필터
        - title(지역포함)? (default true)
        - author? (default true)
        - 필터를 전환하는 과정에서 둘다 꺼지는 과정에서 둘다 꺼져있음에도 전체 목록을 보여주면 이상하기 때문에 안보여주는것으로 결정
    - 모집 등록할때 백엔드에서 제목에 
    - "[${지역}<-hCode보고 DB에서 찾아서 박아넣기] ${제목}"
    - /recruit?query=가나다&time=3&dist=1&page=1&pageSize=10

# 오늘 해야할 일
1. API 명세 최신화
    - 깃 위키 문서 수정
2. 코드 반영
    - 로그인 시 userIdx: 3 필드도 추가해서 보내도록 수정
3. 엔티티 파일 작성
    - name: "h_code"
    - col: name(), code 
       - name: varchar(20); 
       - code: varchar(10) PK;
4. 검색 API에 오늘 스크럼 안건에 나온거 다 처리
5. API 응답에 보내주는 hCode대신 name 필드에 담아서 주기
6. 유닛테스트(Jest, e2e)
