# Sensory Archive Library — 감각을 기록하고 예보하는 3D 도서관

자연의 감각을 ‘윤슬·볕뉘·코모레비’ 같은 감각어 카드로 보관하는 3D 웹 도서관입니다. 기상 빅데이터로 그 감각이 언제, 어디서 다시 일어날지 예보해 사람들을 밖으로 이끕니다.

![감각 도서관 화면: 세이지빛 곡면 서가에 아크릴 감각어 카드가 꽂혀 있고 금빛 빛망울이 떠 있다](https://raw.githubusercontent.com/PaulineshieunPark/sensory-archive-library/main/screenshot-library.png)
## 프로젝트 소개

- **과목:** 2026-2학기 Agentic AI Project (부산대학교 AI융합교육원)
- **만든 사람:** 박시은 (조경학과)
- **시작:** 2026년 1월 규슈대학교 윈터 인바운드 프로그램 발표 아이디어를 웹 서비스로 발전시켰습니다.

기존 아카이브는 지나간 자연을 보관합니다. 감각 도서관은 기록된 감각을 데이터로 바꿔, 사람들이 다음 감각을 만나러 나가게 합니다.

## 주요 기능

1. **감각 도서관** — 곡면 서가를 360°로 둘러보고, 감각어 카드를 꺼내면 그 감각의 표본이 열립니다.
2. **감각 표본** — 한 지점의 영상·소리와 메타데이터 키트(환경 데이터, 기술 데이터, 표현의 한계)를 함께 봅니다. 첫 표본은 직접 촬영한 윤슬(Yoonseul_001)입니다.
3. **감각 예보** (개발 중) — 감각어별 발생 조건(태양 고도, 바람, 구름, 습도)을 전 세계 기상 데이터에 대입해 장소·시간별 감각 지수(0–100)를 계산합니다.
4. **기록하기** (개발 중) — 스마트폰으로 찍은 360° 사진·소리·메모를 올리면 날씨와 태양 고도가 자동으로 채워집니다.

![윤슬 표본 화면: 호숫가 윤슬 영상 옆에 메타데이터 키트가 펼쳐져 있다](https://raw.githubusercontent.com/PaulineshieunPark/sensory-archive-library/main/screenshot-specimen.png)
## 사용하는 데이터

| 데이터 | 용도 |
| --- | --- |
| Open-Meteo 기상 API | 전 세계 시간별 기온·습도·바람·구름량 |
| 기상청 단기예보·ASOS | 국내 장소 예보 보강, 표본 시각의 실제 조건 |
| 국립해양조사원 해양 관측 | 수온·파고 (윤슬, 해무, 물안개) |
| SunCalc | 태양·달 고도와 방위 계산 |
| OpenStreetMap Overpass | 수면·숲 등 장소 조건 판별 |
| 사용자 표본 | 예보를 보정하는 실제 관측 데이터 |

## 기술

Three.js (WebGL) · HTML/CSS/JavaScript · Web Audio · 에이전틱 AI(기획·코딩·배포) · GitHub Pages / Vercel 배포

## 실행 방법

- **웹에서 보기:** [배포 주소 입력 예정]
- **내 컴퓨터에서 보기:** 이 레포를 내려받아 폴더에서 `python3 -m http.server` 실행 후 `http://localhost:8000` 접속

## 파일 구성

```
index.html                    감각 도서관 웹페이지 (Three.js)
yoonseul.mp4                  윤슬 표본 영상 (Yoonseul_001)
docs/screenshot-library.png   도서관 화면 캡처 (대표 이미지)
docs/screenshot-specimen.png  표본 화면 캡처
```
