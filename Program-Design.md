# 와이어프레임

## 데스크탑(PC)
### 첫 화면: 랜딩 페이지
![image](uploads/dac6f5b48f62c9595eb8ad558b703849/image.png)

### 메인 화면: 대피소 검색 페이지
![image](uploads/0be7a2e47b690d0549cc2b19b3071786/image.png)

### 메인 화면: 대피소 검색 리스트
![image](uploads/db86961994a34973395eeb4561ab5ecb/image.png)

### 메인 화면: 대피소 상세 모달창
![image](uploads/0d1d4c70a2f5e313fa745352396d9694/image.png)

### 뉴스 화면: 뉴스 리스트 & 워드 클라우드
![image](uploads/5a4e317a9f8fbd2ed083df6ceca8ea78/image.png)

---

## 모바일(Smartphone)
### 메인 화면: 대피소 검색 리스트
![image](uploads/122e816aa15b76fe3218bf4a389f02a9/image.png)

### 뉴스 화면: 뉴스 리스트 & 워드 클라우드
![image](uploads/35a10a81db41dd4273a924d8fc27626c/image.png)

# Swagger
## 링크
**https://j6a403.p.ssafy.io/api/swagger-ui/**

## 스크린샷
![j6a403.p.ssafy.io_api_swagger-ui___1_](uploads/52ac6781002c31d96275155db01fa5c9/j6a403.p.ssafy.io_api_swagger-ui___1_.png)

## API 명세서

### 공통 API
- redirectRoot(/error): 정상적이지 않은 API를 호출 시 에러를 반환하는 API

### GeoCoding API(/api/api/geo)
- getReverseGeoCoding(/): 네이버 API에 위경도를 넘겨줘 동 정보를 반환하는 API

### Shelter API(/api/api/shelters)
- 민방위 대피소 이름명 정보 조회(/areasearch/defenses/{title}): **민방위 대피소 이름**을 변수로 대피소 상세 정보 리스트 조회하는 API
- 지진옥외 대피소 이름몀ㅇ 정보 조회(/areasearch/earthquakes/{title}): **지진옥외 대피소 이름**으로 대피소 상세 정보 리스트 조회하는 API
- 민방위 대피소 상세 정보 조회(/detail/earthquakes/{shelter_id}): **지진옥외 대피소 _id**로 대피소 상세 정보를 조회하는 API
- 민방위 대피소 리스트 조회(/list​/defenses): query 매개변수로 **위도와 경도** 값을 넘겨받아 사용자의 현재 위치에서 가까운 순으로 민방위 대피소를 탐색하는 API
- 지진 대피소 리스트 조회(/list/earthquakes): query 매개변수로 **위도와 경도** 값을 넘겨받아 사용자의 현재 위치에서 가까운 순으로 지진 대피소를 탐색하는 API
- 민방위 대피소 이름명 정보 조회(/namesearch/defenses/{title}): **대피소 이름** 으로 민방위 대피소 이름 워드로 대피소 상세 정보 리스트 조회하는 API
- 지진옥외 대피소 이름명 정보 조회(/namesearch/earthquakes/{title}): **대피소 이름** 으로 지진대피소 이름 워드로 대피소 상세 정보 리스트 조회하는 API

### Word Clout API(/api/api/wordcloud)
- 워드 클라우드 조회(/): 재난 뉴스 기사를 형태소 분석한 데이터를 모두 반환하는 API

### News List API(/api/api/news)
- 뉴스 정보 리스트 반환 API(/list): 모든 뉴스의 제목과 약 100자 가량의 내용 미리보기, 링크를 반환하는 API
- 전체 뉴스 개수 반환 API(/allcount): DB 내 저장된 전체 뉴스의 개수를 반환하는 API
- 뉴스 정보 리스트 페이징 반환 API(/list/page): **한 번에 가져갈 뉴스의 개수와, 페이지**를 query 매개변수로 넘겨받아 리밋별 페이지만큼 해당되는 뉴스의 제목과 약 100자 가량의 내용 미리보기, 링크를 반환해주는 API