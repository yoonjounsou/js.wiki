## Method
### (1) 부산광역시에 대한 Shapefile을 찾고 QGIS에 불러오기
* shapefile명 : LARD_ADM_SECT_SGG_부산
* 출처 : http://data.nsdi.go.kr/dataset/15144
* 기존 좌표계 : korea 2000/Unified CS(EPSG : 5179)
![사진1|500*500](https://github.com/yoonjounsou/js/assets/143980347/903dafcf-3504-434c-a866-c6095a408ad4)

_사진 이름을 적으세요_

### (2) 해당 지역에 대한 스프레드시트(csv 또는 xls)를 가져오기
- 스프레드시트에 대한 보고서(이름, 필드, 크기, 항목 수, 범위 등)
- 위의 모양 파일에 결합할 필드를 지정하세요.
- "join" 과정에 필요한 모든 과정을 보여줍니다. (관련 화면 캡처 이미지 모두 첨부)

### (3)지오레퍼런서 실행
    ![지오레퍼런서 과정](https://github.com/yoonjounsou/js/assets/143980347/eb9fe329-5c7e-451e-8220-0f8e224147df)
      좌표가 없는 이미지에 지상기준점(GCP)를 입력하고 대응되는 위치를 QGIS 지도상에서 선택하여 이미지를 변환함
      이 이미지에서는 GCP를 총 6곳을 입력함
      ![결과](https://github.com/yoonjounsou/js/assets/143980347/73831550-f74c-43b9-b5b5-bf0794b78089)
      (비교 사진1)
      ![결과2](https://github.com/yoonjounsou/js/assets/143980347/5567570d-3abc-435b-8941-ebfcd63ecc39)
      (비교 사진2)

