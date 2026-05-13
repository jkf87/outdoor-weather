# CLAUDE.md

이 파일은 Claude Code (claude.ai/code)가 이 저장소의 코드에서 작업할 때 필요한 지침을 제공합니다.

## 저장소 구조

개인 작업 공간(`원자력연구원실습`, "KAERI internship")으로, 두 개의 **독립적이고 관련 없는 결과물**이 포함되어 있습니다. 공유되는 빌드 시스템, 패키지 매니페스트 또는 테스트 모음이 없습니다. 각 파일을 별도의 프로젝트로 취급하세요.

- `dashboard.html` — 단일 파일 날씨 대시보드(HTML + vanilla JS + CDN을 통한 Leaflet). 서버가 필요 없으며 디스크에서 직접 열 수 있습니다.
- `hf_papers.py` — HuggingFace Daily Papers를 스크랩하고 스타일이 적용된 HTML 보고서를 생성하는 단일 파일 Python 3 스크립트(표준 라이브러리만 사용).
- `note.md` — `dashboard.html`을 만들게 된 원본 아이디어 노트입니다. 대시보드를 수정할 때는 이곳에 나열된 목표(한 달 단위 야외활동 가능 여부, GPS 매번 재확인, 위성/레이더 활용)에 부합하게 유지해야 합니다.
- `papers_*.html` / `papers_*.json` — `hf_papers.py`에서 생성된 결과물이며 소스 코드가 아닙니다.

## 실행 방법

```bash
# 대시보드 — 브라우저에서 열기만 하면 됩니다 (file:// 작동함)
open dashboard.html

# HF 논문 수집기
python3 hf_papers.py                       # 오늘 날짜
python3 hf_papers.py 2026-05-12            # 특정 날짜
python3 hf_papers.py --out papers.html     # 사용자 지정 출력 경로
python3 hf_papers.py --json                # 원시 JSON 파일도 함께 생성
```

Lint/테스트 명령어가 없습니다. 두 파일 모두 표준 라이브러리와 CDN만 사용하므로 `pip install`이나 `npm install`이 필요하지 않습니다.

## dashboard.html — 명확하지 않은 설계 요소들

대시보드는 접근 제한이 각기 다른 여러 외부 소스를 혼합하여 사용합니다. 어떤 기술이 어느 소스에 속하는지 이해하면 시간을 절약할 수 있습니다:

- **Open-Meteo** (`api.open-meteo.com`, `air-quality-api.open-meteo.com`)는 `fetch()`를 통해 호출되는 유일한 소스입니다. 키가 필요 없고 CORS가 열려 있으며, 최대 **16일**의 예보를 반환합니다(따라서 `note.md`의 "한 달"은 16일로 구현되어 있으며, 그 이상 연장하려면 유료/키가 필요한 소스가 필요합니다).
- **RainViewer** 레이더 타일은 Leaflet 타일 레이어로 가져옵니다(타일 이미지에는 CORS 문제가 없습니다).
- **기상청(KMA) 천리안 위성 2A호(GK2A)** 통합이 다소 까다롭습니다 — 아래 내용을 참고하세요.

### 기상청(KMA) 위성 연동

기상청은 CORS 헤더를 전송하지 **않으므로**, 브라우저에서 `weather.go.kr/wnuri-img/rest/sat/images/gk2a.do`에 대해 `fetch()`를 호출하면 실패합니다. 대시보드는 JSON 목록 조회를 완전히 피하고 다음과 같이 이미지 URL을 결정론적으로 재구성합니다:

- 이미지 URL 패턴: `https://www.weather.go.kr/w/repositary/image/sat/gk2a/KO/gk2a_ami_le1b_rgb-cs_ko005lc_<YYYYMMDDHHMM>.thn.jpg`
- 타임스탬프는 **2분** 단위의 **UTC** 기준입니다. 게시 지연 시간은 약 4~6분입니다.
- 기상청은 존재하지 않는 타임스탬프에 대해 404가 아닌 **약 4KB 크기의 플레이스홀더 이미지와 함께 HTTP 200**을 반환하므로, `img.onerror`로는 누락된 프레임을 감지할 수 없습니다. `probeImage()`는 `img.naturalWidth > 400`일 때만 참(truthy)으로 평가합니다. 리팩터링 시 이 검사 로직을 유지하세요.
- `<img>`와 `L.imageOverlay`는 CORS의 영향을 받지 않으므로 이미지는 정상적으로 표시됩니다.
- 이미지는 람베르트 정각 원추 도법(Lambert Conformal Conic projection)이지만, Web Mercator 도법의 직사각형 영역 `[[27,114],[47,143]]` 위에 오버레이됩니다. 가장자리(특히 북/남)가 약간 왜곡되는데, 이는 버그가 아니라 의도적인 트레이드오프입니다. 제대로 정렬하려면 Proj4Leaflet이 필요합니다.

### 야외 활동 판단 (Outdoor-activity judgment)

모든 캘린더 셀과 현재 날씨 배지에 있는 녹색/노란색/빨간색 점을 결정하는 로직은 `judge({tmax,tmin,precip,pop,pm25,pm10,wind,code})`에 집중되어 있습니다. 임계값(Thresholds)은 이 한 곳에 모여 있으므로, 각 호출 위치가 아닌 이곳에서 수정하세요.

### 초기화 순서 (Boot order)

`boot()`는 위치 정보(geolocation)를 필요로 합니다. 권한이 거부되면 캘린더와 현재 날씨 패널은 비어 있는 상태로 유지되지만, `refreshSat()`는 스크립트 로드 시 독립적으로 실행되고 2분마다 반복되도록 설정되어 있어, GPS 없이도 GK2A 전체 보기 패널은 정상적으로 채워집니다.

## hf_papers.py — 설계 요소

- 순수 표준 라이브러리(`urllib`, `argparse`, `html`, `json`)만 사용합니다. 타사 종속성이 없습니다. 이유 없이 `requests`나 `jinja2`를 도입하지 마세요.
- HTML은 f-string을 통해 조립되며, 모든 사용자 제어 필드에는 `html.escape()`가 적용됩니다. CSS는 f-string 내부의 중괄호를 이스케이프하기 위해 `{{` / `}}`를 사용합니다 — 스타일을 편집할 때 이를 유지하세요.
- 엔드포인트: `https://huggingface.co/api/daily_papers?date=YYYY-MM-DD`. JSON 구조는 최상위 필드와 중첩된 `paper` 객체를 혼합하여 사용합니다. `render_html`은 둘 모두에서 방어적으로 읽어옵니다 (`item.get("title") or paper.get("title")`).
- 출력 파일명은 기본적으로 현재 디렉토리의 `papers_<date>.html`로 설정됩니다.

## Git 규칙 (Git conventions)

로컬 전용 단일 `main` 브랜치만 사용합니다. 초기 커밋은 Conventional Commits 스타일(`feat: …`)을 사용했으며 `Co-Authored-By: Claude` 트레일러를 포함했습니다. 새 커밋에도 이 스타일을 유지하세요. 생성된 `papers_*` 파일들은 의도적으로 추적하지 않도록(untracked) 남겨두었으니, 명시적으로 요청받지 않는 한 커밋에 포함시키지 마세요.
