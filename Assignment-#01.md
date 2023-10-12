# 1. Get a shapefile for any area in Korea
* 배경지도 설정

배경지도는 오픈스트리트맵을 사용한다.

<img width="1280" alt="스크린샷 2023-10-06 191940" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/761c997c-cc1b-4616-8fa0-b76809f6560a">

***

* 시군구 행정구역 SHP 파일

파일명 : sig.shp

용량  : 20,994KB

출처  : GIS DEVELOPER 

총 객체 수 : 250

필드 수 : 3

필드 구성 : SIG_CD | SIG_ENG_NM | SIG_KOR_NM

<img width="1280" alt="스크린샷 2023-10-06 191716" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/91c3a1fb-b8eb-430a-a987-b5632e231a39">

가장 최신의 2023년 7월 업데이트를 다운로드 한다.

<img width="1280" alt="스크린샷 2023-10-06 192513" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/bc41fa80-9517-44bf-8fce-6b8241eaca49">

다운로드한 파일은 압축해제해 .shp 파일을 드래그해 불러온다.

<img width="722" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/5fc86855-2451-4b1c-909c-67fe6f117d5e">

속성테이블을 열어 250개의 객체를 확인한다.

***

* 좌표계 지정

시군구 행정구역 shp파일의 좌표계를 지정한다.

좌표계 : 투영 좌표계, Transverse Mercator, Korea 2000 / Unified CS, EPSG:5179

<img width="752" alt="스크린샷 2023-10-06 192728" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/2edd1881-e22d-4efd-915d-355c2138b545">

***

* 시군구 행정구역 SHP 파일을 불러온 모습

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/c36bc986-1c0c-44f6-9412-196c01f11f02">


***

* 스프레드시트 자료 다운로드

목적 : 현 국내 철도역과 인구 출생사망과의 관계를 보기 위함.

파일명 : 시군구_인구동태건수_및_동태율_출생_사망_혼인_이혼__20231012115905.xlsx

용량 : 12KB

출처 : 통계청 KOSIS

총 객체 수 : 303

필드 수 : 2

필드 명 : 행정구역별 | 자연증가건수 (명)


<img width="240" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/dbdf7649-b86a-4ec5-a986-65ca0f194e4c">
<img width="240" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/3a560d5c-b6e2-40de-831b-da7503e960a9">

맨 오른쪽 위의 조회설정에서 항목은 자연증가건수(명)을 선택한다.

행정구역별은 1,2 레벨을 선택한다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/469e6e58-9c22-496f-b41c-708ae23468ca">

위와 같이 조회된다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/596c667e-106c-40f7-84c5-6bb5a3b42435">

오른쪽 조회설정 옆의 다운로드를 누른다.

파일 형태는 xlsx을 선택한다.

시점 정렬은 오름차순을 선택한다.

소수점은 수록자료형식과 동일을 선택한다.

***


* 스프레드시트 자료 조정

<img width="640" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/b8e0ce43-85ef-4413-9bfd-f2759c45ddb0">

시군구 SHP파일과 불러온 스프레드시트의 파일 중 위와 같이 일반시 행정구역 안의 구 행정구역 같은 경우 셀 안의 내용이 서로 일치하지 않는다.

이 부분을 찾아 수정한다.

<img width="739" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/872d36c2-3fc5-420c-8d18-3d54f9c421d0">

공백을 스프레드시트의 '찾기 및 바꾸기' 기능을 이용해 제거한다.

<img width="739" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/940ca289-4b77-4430-975e-1016604ecc62">
<img width="739" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/29af57ed-8bdd-4c3c-86b7-43358130d9d9">

맨위에는 병합된 셀이 있다.

<img width="739" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/55c40e72-4179-4c55-b61f-884a079fb675">

병합된 셀을 2줄로 분할해준다.

<img width="429" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/3c3bc25f-f8c6-4116-a029-8cdc74d33aae">

ROW 값을 조정해 필드명을 1행으로 조정한다.

자연증가건수 (명) 필드의 형식을 String -> Integer 로 변경한다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/d33d16a5-fc52-43f4-84e4-cdfdc7482eb9">

속성테이블을 열어 303개의 객체를 확인한다.

***

* 조인

시군구 SHP파일 선택 > 속성 > 조인

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/514b3461-e1e2-4cdd-8bb4-b2c069330f98">

조인 레이어는 시군구 레이어를 선택한다.

조인 필드는 행정구역별을 선택한다.

대상 필드는 SIG_KOR_NM을 선택한다.

<img width="863" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/0429d96d-a740-4a43-8e58-efd6cf72cdd6">

250개의 객체가 모두 조인되었다.

***

* 속성자료 공간화

메뉴바에서 벡터 > 도형도구 > 중심점 선택

<img width="443" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ce7963f9-fc0e-44fc-8fb7-e05156675521">

중심점 창에서 입력레이어와 중심점 파일이름 지정

<img width="580" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/4502bcf1-5faa-4061-aa3e-e15443a9654a">

정상적으로 실행이 된다면 아래 그림과 같이 속성자료가 점 형태의 공간데이터로 변환이 됨

***

* 열지도 작성

위에서 얻은 점 형태의 공간데이터로 변환된 속성자료를 토대로 열지도를 작성할 수 있음

점 형태의 공간데이터로 변환된 레이어를 우클릭하고 레이어 속성창을 열고 심볼에서 열지도 선택

사진

색상램프와 투명도 등을 조절하여 열지도를 작성



원래 좌표계 이름
속성테이블 필드, 고유코드등
총 자료수, 필드 수

# 2. Get a spreadsheet (csv or xls) for the area
* 자료 가져오기

***

* 지오코딩

가져온 자료에 위도, 경도 좌표가 누락된 부분이 있음. //구체적으로

민간 GIS 분석회사인 biz-gis.com 에서 제작해 무료 배포하는 X-ray map을 사용해 변환

단, 한번에 변환할 수 있는 양이 100개까지이므로 100개 이상 되는 경우 100개씩 구분하여 변환

총 215개 이므로 3개로 분할하였음.

//사진

www.biz-gis.com의 메인화면에서 웹용 X-ray Map을 클릭

메인메뉴에서 추가 및 심볼 > Geocoding Tool 선택

//사진

지오코딩 메뉴창에서 엑셀파일 열기 클릭

//사진

지오코딩으로 변환할 엑셀파일 선택

주소에 해당하는 열을 선택 후 지오코딩 실행

//사진

지오코딩 실행결과 다음과 같이 x, y 좌표값이 담긴 CSV파일이 생성됨

//사진

변환된 주소를 내보내기 위해 엑셀저장 클릭 > 경위도 좌표 선택 후 저장

//사진

***

엑셀 파일을 csv형식으로 저장해줍니다.

<img width="631" alt="스크린샷 2023-10-06 193137" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/0f95613a-bac7-4819-bfb7-8e61eb94aace">


구분자로 분리된 텍스트 불러오기 기능을 사용하여 저장한 csv파일을 QGIS 불러옵니다.

<img width="830" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/c4d83bc5-c933-4835-9ab6-66d817c42f46">


<img width="1280" alt="스크린샷 2023-10-06 194741" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/fc2aecb0-1351-41c7-a8b2-6a35225d8975">


# 3. Perform georeferencing