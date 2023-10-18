## 부산광역시에 분포된 명소를 알아보자
### (1) 부산광역시에 대한 Shapefile을 찾고 QGIS에 불러오기
- shapefile명 : LARD_ADM_SECT_SGG_부산
- 좌표계 : korea 2000/Unified CS(EPSG : 5179)
- 출처 : http://data.nsdi.go.kr/dataset/15144
<img src="https://github.com/yoonjounsou/js/assets/143980347/903dafcf-3504-434c-a866-c6095a408ad4" width="1000" height="600"/>

_(부산광역시 shp)_

### (2) 부산의 명소에 대한 spreadsheet(xls)를 가져오기
#### 1. 새 레이어에 spreadsheet 추가하기
   - spreadsheet 이름 : 부산광역시_부산명소정보 서비스
   - 필드 수 : 20개
   - 항목 수 : 137개
   - 크기 : 162KB
   - 출처 : https://data.busan.go.kr/apiSet/detail.nm
<img src="https://github.com/yoonjounsou/js/assets/143980347/9041fc4e-a06d-4985-81ec-227e33de6190" width="1000" height="600"/>

_(spreadsheet 추가과정)_

<img src="https://github.com/yoonjounsou/js/assets/143980347/69577d2a-2b63-4fba-a473-d9271f4eda31" width="1000" height="600"/>

_(추가된 spreadsheet)_

#### 2. join하기
  - 목표 : 지역구마다 어떤 명소가 있는지 알아보기 위해서 join을 시도함
  - 필드 선택 방법 : 서로 공통되는 필드를 선택해야함
<img src="https://github.com/yoonjounsou/js/assets/143980347/8494ae95-0997-4418-a36e-f40f72a41944" width="1000" height="500"/>

_(공통 필드 찾기)_

<img src="https://github.com/yoonjounsou/js/assets/143980347/2f21e1c0-4756-4a60-ab4d-de7de306647f" width="1000" height="600"/>

_(join 설정)_

<img src="https://github.com/yoonjounsou/js/assets/143980347/f68b08c5-a099-4eef-a075-4578642e7997" width="1000" height="600"/>

_(join 결과)_

### (3)지오레퍼런싱(Georeferencing)
- 래스터 데이터의 각 화에서 실세계 좌표를 할당하는 과정
- 사용된 지도 : 구글 지도
- 사용된 지도의 출처 : https://www.google.com/maps?authuser=0 (설정에서 라벨 제거)
<img src="https://github.com/yoonjounsou/js/assets/143980347/7e9c46dc-4dec-430f-bc48-71e61790d0bd" width="1000" height="600"/>

_(좌표가 적용되지 않은 지도)_

<img src="https://github.com/yoonjounsou/js/assets/143980347/62012051-0236-46b4-938c-760ff9fa82be" width="1000" height="600"/>

_(지오레퍼런싱)_

<img src="https://github.com/yoonjounsou/js/assets/143980347/fea997da-3174-4a12-81f8-f61632bf8719" width="1000" height="600"/>

_(실제 지도와의 비교결과)_

- 지오레퍼런싱한 지도 좌표계 : korea 2000/Unified CS(EPSG : 5179)  

### (4)지오레퍼런싱 결과 수정
- 실제 지도와 비교를 해본 결과 맞지 않는 부분을 발견
- 지오레퍼런스에 들어가 잔여 비교

<img src="https://github.com/yoonjounsou/js/assets/143980347/9777646c-79c5-4477-835a-ca097d4c8e2d" width="1000" height="600"/>

_(잔여 값)_

<br>

- 잔여가 발생하는 이유 : 벡터자료인 지도 캔버스와 다르게 구글 지도 이미지는 래스터 자료라 정확하게 좌표를 입력하는데 어려움
- 지오레퍼런서에서 잔여가 큰 값들을 제외시켜서 평균오차를 작게 만듬

<br>

<img src="https://github.com/yoonjounsou/js/assets/143980347/1f3f0846-a3ce-4348-9da7-34f133244e81" width="1000" height="600"/>

_(평균오차가 최소일때 지도)_
