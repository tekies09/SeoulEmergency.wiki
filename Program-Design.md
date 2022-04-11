# 와이어프레임

## 데스크탑(PC)
### 첫 화면: 랜딩 페이지
![image](https://user-images.githubusercontent.com/58842550/162667966-3f5b6c6e-b65c-4c83-8bc6-65135a9e8005.png)

### 메인 화면: 대피소 검색 페이지
![image](https://user-images.githubusercontent.com/58842550/162667990-f394dbb3-8a49-406d-be12-c9cb920d9c73.png)

### 메인 화면: 대피소 검색 리스트
![image](https://user-images.githubusercontent.com/58842550/162668007-338eb92b-38f2-4916-817e-0332e78b0ca9.png)

### 메인 화면: 대피소 상세 모달창
![image](https://user-images.githubusercontent.com/58842550/162668017-a173c151-9808-4e75-a1ac-9aff266e103d.png)

### 뉴스 화면: 뉴스 리스트 & 워드 클라우드
![image](https://user-images.githubusercontent.com/58842550/162668034-856d17ad-3dc3-46f5-838a-68e4a90594d9.png)

---

## 모바일(Smartphone)
### 메인 화면: 대피소 검색 리스트
![image](https://user-images.githubusercontent.com/58842550/162668059-aea2cafb-9798-4ad5-90dd-a870d527a9f4.png)

### 뉴스 화면: 뉴스 리스트 & 워드 클라우드
![image](https://user-images.githubusercontent.com/58842550/162668075-0065f620-1028-45c4-bbcb-a573d78bb800.png)
# Swagger
## 링크
**https://j6a403.p.ssafy.io/api/swagger-ui/**

## 스크린샷
![image](https://user-images.githubusercontent.com/58842550/162668127-95b3e42d-4883-467d-9c6a-13276c04c277.png)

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