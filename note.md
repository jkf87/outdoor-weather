# 매일 아침 GPS 기준 날씨 대시보드

## 목적
한 화면에서 **16일치 야외활동 가능 여부**를 판단한다. 매 실행 시 GPS로 위치를 재확인하고, 위성·레이더·예보·대기질을 통합 표시한다.

야외활동 가능 여부 판정의 핵심 입력: 강수, 최고/최저 기온, PM2.5/PM10, 풍속, 뇌우 여부.

## 데이터 소스
| 항목 | 소스 | 비고 |
|---|---|---|
| 예보 (16일) | Open-Meteo `/v1/forecast` | 키리스, CORS OK |
| 대기질 (5일) | Open-Meteo `/v1/air-quality` | PM2.5 + PM10 |
| 위성 (구름) | KMA GK2A RGB-CS | `<img>` 직접 로드 (CORS 우회), 2분 간격 |
| 레이더 | RainViewer | KMA 레이더는 CORS 미지원이라 대체 채택 |
| 일출/일몰 | Open-Meteo `daily.sunrise/sunset` | 표시만, 판정 입력 아님 |

레퍼런스:
- KMA GK2A 위성: https://www.weather.go.kr/w/weather/satellite/gk2a.do
- KMA 레이더: https://www.weather.go.kr/w/weather/radar.do

## 야외활동 판정 임계값
`judge()` (index.html:216) 와 **1:1 일치해야 함**. 코드 수정 시 본 표도 함께 갱신할 것.

| 등급 | 조건 (하나라도 충족 시 해당 등급) |
|---|---|
| 🔴 비추천 (bad) | 강수 ≥10mm · 폭염 tmax ≥33° · 한파 tmin ≤-5° · PM2.5 >75 · PM10 >150 · 강풍 ≥14 m/s · 뇌우 (WMO ≥95) |
| 🟡 주의 (warn) | 강수 ≥1mm · 강수확률 ≥70% · tmax ≥30° · tmin ≤2° · PM2.5 >35 · PM10 >80 · 바람 ≥9 m/s |
| 🟢 가능 (good) | 위 조건 모두 미해당 |

## 핵심 동작 규약
- 위치는 매 `boot()` 실행마다 GPS로 재확인한다.
- GPS 거부/실패 시 **서울(37.5665, 126.9780) fallback** 으로 동작하고 헤더에 "서울 기준 임시 표시"를 노출한다.
- 위성 풀뷰(`refreshSat`)는 GPS 권한과 무관하게 스크립트 로드 즉시 + 2분 간격으로 동작한다.
- 캘린더는 16일 + 앞쪽 빈칸으로 7열 격자. 첫째 날의 요일을 기준으로 정렬한다.

## 알려진 제약
- "한 달" 목표 vs **Open-Meteo 무료 16일 한계**. 그 이상은 유료/키발급 소스(예: Visual Crossing) 도입 필요.
- 대기질 예보는 **5일까지만 정확**. 6일째부터 캘린더 칸의 PM 정보는 비표시(`renderCalendar` 가 자동 처리).
- KMA GK2A는 누락 시각에도 **HTTP 200 + placeholder (~4KB)** 를 반환 → `probeImage()` (index.html:288) 에서 `naturalWidth > 400` 으로 판별한다. 리팩터 시 이 가드를 유지할 것.
- 위성 영상(LCC 투영)을 Web Mercator에 사각형 경계 `[[27,114],[47,143]]` 로 덮어쓰므로 **가장자리 왜곡** 발생. Proj4Leaflet 도입 시 해결되나 의도된 trade-off.

## 비목표
- 야간 활동 별도 분류 (일출/일몰은 표시만, `judge()` 입력 아님)
- 알림/푸시
- 다중 위치 비교
- KMA 레이더 프록시 서버 구축
