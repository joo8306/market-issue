# WFE 국가별 거래소 구성

`data/wfe_country_map.csv`를 사람이 읽기 쉽게 정리한 목록입니다. 상장사 수·시가총액은 **상장 거래소**만 합산하고, 대체거래소는 거래대금 '대체거래소 포함' 기준에만 더합니다.

- 유로넥스트는 유로넥스트 월간 통계의 시장별 비중으로 프랑스·네덜란드·이탈리아·벨기에·포르투갈·아일랜드·노르웨이로 나눕니다 (각 나라의 '지수만' 거래소는 대표지수용).
- 같은 회사가 여러 거래소에 상장된 경우(인도 BSE·NSE 등)의 중복은 WFE 공개 자료에 없어 빼지 못했습니다.
- 이름이 바뀐 거래소(나미비아 2026년, 코스타리카 2025년)는 옛 이름·새 이름이 기간이 겹치지 않아 이중 계산되지 않습니다.
- 카자흐스탄은 '큰 거래소 하나만' 원칙에 따라 시가총액이 큰 AIX만 반영합니다 (국내 상장사 수는 KASE가 더 많음).

| 지역 | 국가 | 상장사 수·시총에 합산하는 거래소 | 그 외 (용도) | 메모 |
|---|---|---|---|---|
| APAC | 뉴질랜드 | NZX Limited | - |  |
| APAC | 대만 | Taipei Exchange · Taiwan Stock Exchange | - | TPEx: 정식 2부 시장 (코스닥과 유사) |
| APAC | 말레이시아 | Bursa Malaysia | - |  |
| APAC | 방글라데시 | Dhaka Stock Exchange | - |  |
| APAC | 베트남 | Hochiminh Stock Exchange | - | 하노이거래소는 WFE 표에 없음 |
| APAC | 부탄 | Royal Securities Exchange of Bhutan | - |  |
| APAC | 스리랑카 | Colombo Stock Exchange | - |  |
| APAC | 싱가포르 | Singapore Exchange | - |  |
| APAC | 아르메니아 | Armenia Securities Exchange | - |  |
| APAC | 아제르바이잔 | Baku Stock Exchange | - |  |
| APAC | 인도 | BSE India Limited · National Stock Exchange of India | - | 인도 BSE·NSE 합산 (결정 C1). 같은 대형주가 양쪽에 상장돼 시총·상장사 수가 이중 계산될 수 있음 |
| APAC | 인도네시아 | Indonesia Stock Exchange | - |  |
| APAC | 일본 | Japan Exchange Group | - |  |
| APAC | 중국 | Shanghai Stock Exchange · Shenzhen Stock Exchange | National Equities Exchange and Quotations (제외) | 신삼판: 비상장 중소기업 장외 성격 시장 → 전부 제외 (결정 C3) |
| APAC | 카자흐스탄 | Astana International Exchange | Kazakhstan Stock Exchange (제외) | 카자흐스탄은 시총이 큰 AIX만 사용 (결정 C5, 중복 상장 가능성) |
| APAC | 태국 | The Stock Exchange of Thailand | - |  |
| APAC | 파키스탄 | Pakistan Stock Exchange | - |  |
| APAC | 필리핀 | Philippine Stock Exchange | - |  |
| APAC | 한국 | Korea Exchange | - | 코스피·코스닥 합계 |
| APAC | 호주 | ASX Australian Securities Exchange | - |  |
| APAC | 홍콩 | Hong Kong Exchanges and Clearing | - | 중국과 별도 (결정 C2) |
| Americas | 멕시코 | Bolsa Institucional de Valores de Mexico · Bolsa Mexicana de Valores | - | WFE 표에는 거래대금만 있음 |
| Americas | 미국 | NYSE · Nasdaq - US | Cboe Global Markets (대체거래소 (거래대금 '대체거래소 포함'에만)) · MIAX Exchange Group (대체거래소 (거래대금 '대체거래소 포함'에만)) | 대체거래소: 상장 없이 거래만 (거래대금 '대체거래소 포함' 기준에만) |
| Americas | 버뮤다 | Bermuda Stock Exchange | - |  |
| Americas | 브라질 | B3 - Brasil Bolsa Balcão | - |  |
| Americas | 자메이카 | Jamaica Stock Exchange | - |  |
| Americas | 칠레 | Bolsa de Comercio de Santiago | Bolsa Electronica de Chile (제외) | 칠레는 큰 거래소(산티아고)만 사용 (결정 C5, 중복 상장 가능성) |
| Americas | 캐나다 | Canadian Securities Exchange · TMX Group | - | 토론토증권거래소 등 |
| Americas | 코스타리카 | Bolsa Nacional de Valores de Costa Rica · Bolsa Nacional de Valores | - |  |
| Americas | 콜롬비아 | Bolsa de Valores de Colombia | - |  |
| Americas | 파나마 | Bolsa Latinoamericana de Valores (Latinex) | - |  |
| Americas | 페루 | Bolsa de Valores de Lima | - |  |
| EMEA | UAE | Abu Dhabi Securities Exchange · Dubai Financial Market | - |  |
| EMEA | 가나 | Ghana Stock Exchange | - |  |
| EMEA | 그리스 | Athens Stock Exchange | - |  |
| EMEA | 나미비아 | Namibia Securities Exchange · Namibian Stock Exchange | - |  |
| EMEA | 나스닥 북유럽·발트(7개국) | Nasdaq Nordic and Baltics | - | 스웨덴·덴마크·핀란드·아이슬란드·에스토니아·라트비아·리투아니아 합계 (나라별 구분 불가) |
| EMEA | 나이지리아 | Nigerian Exchange | - |  |
| EMEA | 남아공 | Johannesburg Stock Exchange | - |  |
| EMEA | 네덜란드 | Euronext Amsterdam (유로넥스트 월간 통계 비중으로 분리) | Euronext Amsterdam (지수만 사용) | 지수만 |
| EMEA | 노르웨이 | Euronext Oslo (유로넥스트 월간 통계 비중으로 분리) | Euronext Oslo (지수만 사용) | 지수만 |
| EMEA | 덴마크 | - | NASDAQ OMX Nordic Copenhagen (지수만 사용) | 지수만 |
| EMEA | 독일 | Deutsche Boerse AG | Boerse Stuttgart (대체거래소 (거래대금 '대체거래소 포함'에만)) | 지역 거래소: 주로 개인 투자자 거래 (거래대금만) / 프랑크푸르트 |
| EMEA | 러시아 | Moscow Exchange | - |  |
| EMEA | 루마니아 | Bucharest Stock Exchange | - |  |
| EMEA | 룩셈부르크 | Luxembourg Stock Exchange | - |  |
| EMEA | 르완다 | Rwanda Stock Exchange | - |  |
| EMEA | 모로코 | Bourse de Casablanca | - |  |
| EMEA | 모리셔스 | Stock Exchange of Mauritius | - |  |
| EMEA | 몰타 | Malta Stock Exchange | - |  |
| EMEA | 바레인 | Bahrain Bourse | - |  |
| EMEA | 벨기에 | Euronext Brussels (유로넥스트 월간 통계 비중으로 분리) | Euronext Brussels (지수만 사용) | 지수만 |
| EMEA | 벨라루스 | Belarusian Currency and Stock Exchange | - |  |
| EMEA | 보츠와나 | Botswana Stock Exchange | - |  |
| EMEA | 불가리아 | Bulgarian Stock Exchange | - |  |
| EMEA | 사우디아라비아 | Saudi Exchange (Tadawul) | - |  |
| EMEA | 서아프리카 지역거래소(8개국) | BRVM | - | 서아프리카 8개국 공동 거래소(BRVM) |
| EMEA | 세이셸 | MERJ Exchange Limited | - |  |
| EMEA | 스웨덴 | - | NASDAQ OMX Nordic Stockholm (지수만 사용) | 지수만 |
| EMEA | 스위스 | SIX Swiss Exchange | - |  |
| EMEA | 스페인 | BME Spanish Exchanges | BME Spanish Exchanges Barcelona (지수만 사용) · BME Spanish Exchanges Bilbao (지수만 사용) · BME Spanish Exchanges Valencia (지수만 사용) | 지수만 |
| EMEA | 슬로바키아 | Bratislava Stock Exchange | - |  |
| EMEA | 슬로베니아 | Ljubljana Stock Exchange | - |  |
| EMEA | 아이슬란드 | - | NASDAQ OMX Nordic Iceland (지수만 사용) | 지수만 |
| EMEA | 아일랜드 | Euronext Dublin (유로넥스트 월간 통계 비중으로 분리) | Euronext Dublin (지수만 사용) | 지수만 |
| EMEA | 오만 | Muscat Stock Exchange | - |  |
| EMEA | 오스트리아 | Vienna Stock Exchange | - |  |
| EMEA | 요르단 | Amman Stock Exchange | - |  |
| EMEA | 우즈베키스탄 | Tashkent Stock Exchange | - |  |
| EMEA | 유럽(다국가) | - | Cboe Europe (다국가 대체거래소 (제외)) | 유럽 여러 나라 종목을 거래만 하는 시장, 나라별 구분 불가 → 국가 표에서 제외 |
| EMEA | 유로넥스트(7개국) | Euronext | - | 유로넥스트 7개국 합계 → 유로넥스트 월간 통계의 시장별 비중으로 나라별 분리 |
| EMEA | 이란 | Iran Fara Bourse Securities Exchange · Tehran Stock Exchange | - |  |
| EMEA | 이스라엘 | Tel-Aviv Stock Exchange | - |  |
| EMEA | 이집트 | The Egyptian Exchange | - |  |
| EMEA | 이탈리아 | Euronext Milan (유로넥스트 월간 통계 비중으로 분리) | Borsa Italiana (지수만 사용) | 지수만 (시총 등은 유로넥스트 밀라노) |
| EMEA | 잠비아 | Lusaka Securities Exchange | - |  |
| EMEA | 체코 | Prague Stock Exchange | - |  |
| EMEA | 카타르 | Qatar Stock Exchange | - |  |
| EMEA | 케냐 | Nairobi Securities Exchange | - |  |
| EMEA | 쿠웨이트 | Boursa Kuwait | - |  |
| EMEA | 크로아티아 | Zagreb Stock Exchange | - |  |
| EMEA | 키프로스 | Cyprus Stock Exchange | - |  |
| EMEA | 탄자니아 | Dar Es Salaam Stock Exchange | - |  |
| EMEA | 튀니지 | Tunis Stock Exchange | - |  |
| EMEA | 튀르키예 | Borsa Istanbul | - |  |
| EMEA | 팔레스타인 | Palestine Exchange | - |  |
| EMEA | 폴란드 | Warsaw Stock Exchange | - |  |
| EMEA | 프랑스 | Euronext Paris (유로넥스트 월간 통계 비중으로 분리) | Euronext Paris (지수만 사용) | 지수만 |
| EMEA | 핀란드 | - | NASDAQ OMX Nordic Helsinki (지수만 사용) | 지수만 |
| EMEA | 헝가리 | Budapest Stock Exchange | - |  |
