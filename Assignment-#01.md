# 1. Get a shapefile for any area in Korea

배경지도로 오픈스트리트맵을 불러옵니다.

<img width="1280" alt="스크린샷 2023-10-06 191940" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/761c997c-cc1b-4616-8fa0-b76809f6560a">


행정구역 SHP파일을 다운로드 합니다.

<img width="1280" alt="스크린샷 2023-10-06 191716" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/91c3a1fb-b8eb-430a-a987-b5632e231a39">


다운로드한 행정구역 SHP파일을 불러옵니다.

<img width="1280" alt="스크린샷 2023-10-06 192513" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/bc41fa80-9517-44bf-8fce-6b8241eaca49">


행정구역 SHP파일의 좌표계를 위 사이트에서 알려주는 EPSG:5179로 맞추어 줍니다.

<img width="752" alt="스크린샷 2023-10-06 192728" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/2edd1881-e22d-4efd-915d-355c2138b545">


# 2. Get a spreadsheet (csv or xls) for the area

엑셀 파일을 csv형식으로 저장해줍니다.

<img width="631" alt="스크린샷 2023-10-06 193137" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/0f95613a-bac7-4819-bfb7-8e61eb94aace">


구분자로 분리된 텍스트 불러오기 기능을 사용하여 저장한 csv파일을 QGIS 불러옵니다.

<img width="830" alt="image" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/c4d83bc5-c933-4835-9ab6-66d817c42f46">


<img width="1280" alt="스크린샷 2023-10-06 194741" src="https://github.com/SeonjaeO/Seonjae_O/assets/144030126/fc2aecb0-1351-41c7-a8b2-6a35225d8975">


# 3. Perform georeferencing