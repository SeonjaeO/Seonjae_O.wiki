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


***

* 스프레드시트 자료 불러오기

<img width="203" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/3ccc5569-e70a-4ee2-86c5-0331bd9f5ca4">

탐색기 왼쪽의 Add Spread sheet Layer ...를 클릭한다.

<img width="429" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/3c3bc25f-f8c6-4116-a029-8cdc74d33aae">

파일을 불러온 후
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

목적 : 현 국내 철도역과 인구 출생사망과의 관계를 보기 위함.

파일명 : 국가철도공단_철도역 정보_20210929.xlsx

용량 : 506KB

출처 : 국가철도공단_철도산업정보센터

총 객체 수 : 215

필드 수 : 24

필드 명 : <html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/alpa3/AppData/Local/Packages/oice_16_974fa576_32c1d314_3321/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/alpa3/AppData/Local/Packages/oice_16_974fa576_32c1d314_3321/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:11.0pt;
	font-family:굴림체, monospace;
	mso-font-charset:129;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#FFCC99;
	mso-pattern:black none;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:돋움, monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



정렬번호 | 주소 | 출처 | 메인이미지경로 | 수정일 | 위도좌표 | 역종 | 역코드 | 역등급 | 관련노선 | 열차정차횟수 | 역이름 | 소속지사 | 역연혁 | 경도좌표 | 여객열차종류 | 역이름_중국어 | 스탬프경로 | 취급업무 | 역이름_영어 | 교통정보URL | 전화번호 | 역소개 | 입력일
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --




</body>

</html>


<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/8e04b3de-a1f4-4f63-84f3-bd7d2e8149f8">


***

* 지오코딩

가져온 자료에 위도, 경도 좌표가 누락된 부분이 있음.

<img width="1280" alt="스크린샷 2023-10-13 113814" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/371ed369-bf33-4d8e-a571-d9114361de77">

민간 GIS 분석회사인 biz-gis.com 에서 제작해 무료 배포하는 X-ray map을 사용해 변환

단, 한번에 변환할 수 있는 양이 100개까지이므로 100개 이상 되는 경우 100개씩 구분하여 변환

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/93f003d9-f2b3-470f-97f3-387a345e5fc3">

www.biz-gis.com의 메인화면에서 웹용 X-ray Map을 클릭

<img width="1280" alt="스크린샷 2023-10-13 125230" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/c2ca3a8d-b67c-4c76-9be9-67b3d38eabc5">

메인메뉴에서 추가 및 심볼 > Geocoding Tool 선택

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/b59b15d1-6a5b-4ac5-b953-6335724e23de">

누락된 역들의 주소를 복사 > 주소가 포함된 문자열을 붙여넣기 > 문자열 정리 클릭

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ed2c5c54-475b-4bc6-9526-7be8098dabd3">

위와 같이 들어가는 것을 볼 수 있음

주소에 해당하는 열을 선택 후 지오코딩 실행

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/2767b6c5-a67e-4bc6-9992-8a496b87e261">

지오코딩 실행결과 다음과 같이 x, y 좌표값이 생성

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/7e878611-998d-4cc3-a7ae-a448e77f1077">

변환된 주소를 내보내기 위해 클립보드 복사 > 경위도 좌표 선택 후 엑셀에 붙여넣기

<img width="1280" alt="스크린샷 2023-10-13 150651" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ee500b8e-4628-4a9d-a23a-7fd82dbd11b0">

붙여넣기 후 시트 바깥 영역은 지워준다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/d8c1abc2-1581-4190-896a-583fda3a2272">


***

* 스프레드시트 자료 불러오기

<img width="203" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/3ccc5569-e70a-4ee2-86c5-0331bd9f5ca4">

탐색기 왼쪽의 Add Spread sheet Layer ...를 클릭한다.

<img width="1120" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/780fbefb-4158-41ed-9b46-c1771dd816b1">

파일을 불러온 후
ROW 값을 조정해 필드명을 1행으로 조정한다.

위도좌표, 경도좌 필드의 형식을 String -> Integer 로 변경한다.

X 필드는 경도좌표를 선택한다.

y 필드는 위도좌표를 선택한다.

좌표계 : 경위도 좌표계, WGS 84 , EPSG:4326

확인 버튼을 눌러 불러온다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/82e81b9e-4e3f-414e-aa36-ef9743309266">

위의 그림과 같이 불러와진다.

<img width="981" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ef96040b-2e45-4e75-9384-841028a2449c">

속성테이블 클릭 > 자료가 215개 불러와진 것을 확인할 수 있다.

***

* 자료 분석

시군구 레이어 선택 > 속성테이블 열기 > 서식을 이용하여 객체선택 필터링 선택

<img width="981" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ed8fad63-86dd-4b06-98b5-92e779e15e4f">

자연증가건수(명) 필드에서 '보다 작음'을 선택하고 0을 입력하면 자연증가건수(명)이 0보다 작은 객체가 모두 선택된다.

<img width="981" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/180244c0-2c5c-417a-abfa-521d14f5d02c">

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/8666668b-38b1-43c5-a6a4-a715794585ae">

2022년 기준 (출생자수-사망자수)>=0 인 지역은 아래와 같다.

서울특별시 성동구, 강서구, 영등포구, 서초구, 송파구, 강동구

부산광역시 북구, 강서구

대구광역시 북구, 달성군

인천광역시 연수구

광주광역시 북구, 광산구

대전광역시 유성구

울산광역시 북구

세종특별자치시

경기도 : 수원시 권선구, 수원시 영통구, 성남시 분당구, 안양시 동안구, 평택시, 안산시 단원구. 고양시 덕양구, 과천시, 오산시, 시흥시, 의왕시, 하남시, 용인시 기흥구, 용인시 수지구, 김포시, 화성시, 광주

충척북도 : 청주시 흥덕구, 청주시 청원구

충청남도 : 천안시 서북구

경상남도 : 창원시 성산구

철도역과 인구 증감의 영향이 있을까 의문이 들어 수행했지만 실제로는 인구가 감소한 지역이 너무 많다.

2022년 만 두고 보았기 때문에 코로나19의 사망자수가 많이 집계되어 위와 같이 나타났을 수도 있다.

***


# 3. Perform georeferencing

국가철도공단에서 4차 국가철도망 사진 다운로드

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/8439e818-dc5c-43a9-b53e-72c2b258803e">

레스터 > 지오레퍼런스 클릭

<img width="322" alt="스크린샷 2023-10-13 160036" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/ebc9fd57-d987-41b9-9253-4b1004df62bd">

레스터 열기 클릭

<img width="158" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/80b11ae3-6f09-4666-b44e-4235b77afb0d">

다운로드한 4차 국가철도망 사진 불러오기

<img width="640" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/f9c194b9-53cc-43f3-9ea0-699d2cc00589">

포인터 추가하기 기능을 사용해 최소 4개 이상 포인터를 추가한다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/a8c2760d-f0f3-4bc4-9698-9cf7c7ac05ae">

변환설정 클릭

변환유형 : 선형

리샘플링 방법 : 최근린이웃

대상공간 참조시스템 : 현재 프로젝트 좌표계 ( EPSG:3857 - WGS 84 / Pseudo-Mercator )

프로젝트 좌표계를 사용하지 않으면 레스터가 출력되지 않는다.

<img width="542" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/b0d3f593-dffe-4c6b-a8e0-f57186406a49">

지오레퍼런싱 시작 클릭

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/d5d9d3ed-ec3d-4b37-97d9-e52ae7b20454">

지오레퍼런싱이 아래와 같이 잘 진행된 것을 볼 수 있다.

<img width="1280" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/7a54b56b-e5c0-47dc-84f8-741c7ca94364">

<img width="300" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/cd31cd63-e688-4873-96fa-89bdcfa6e1d5">
<img width="300" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/1b344060-a2c0-4e97-aa06-eb3c21e1fa14">
<img width="300" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/09f54558-152c-4c89-9662-ae075b9fce94">
<img width="300" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/af1beb43-eb86-424e-aaa2-7e30c12167ac">

