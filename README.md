# CarbonLoop 폐열 회수 시뮬레이터

실외기가 버리는 열로 샴푸 온수를 미리 데우는 키트 CarbonLoop의 동작과 절감 효과를 직접 돌려 보는 웹 시뮬레이터입니다. (팀 엔솔루션)

| 화면 | 주소 끝 | 내용 |
|---|---|---|
| 처음 | `#home` | 표지와 화면 안내 |
| 기계 돌려 보기 | `#machine` | 에어컨을 켜고 끄고, 샴푸 손님을 받고, 고장을 넣으면 팬·펌프·탱크·온수기가 그대로 움직입니다 |
| 샴푸 한 번 계산기 | `#shampoo` | 손님 한 분 → 하루 → 1년 온수 전기요금과 절감액 |
| 하루 운전 상세 | `#detail` | 업종·설치 방식별 하루 온도 곡선, 절감액, 회수기간 |

모든 값은 실측 전 추정 모델입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 시뮬레이터 본체. HTML·CSS·JavaScript가 한 파일에 들어 있어 빌드가 필요 없습니다 |
| `.nojekyll` | GitHub Pages가 파일을 가공하지 않고 그대로 올리도록 하는 빈 파일 (없어도 동작) |
| `README.md` | 이 문서 |

## GitHub Pages로 사이트 만들기

1. GitHub에서 새 저장소를 Public으로 만듭니다. (예: `carbonloop-simulator`)
2. **Add file → Upload files**로 이 폴더 안의 파일을 올리고 **Commit changes**를 누릅니다. `index.html`이 저장소 맨 위에 있어야 합니다.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 고르고 **Save**를 누릅니다.
4. 1~2분 뒤 `https://<사용자이름>.github.io/carbonloop-simulator/` 로 열립니다.

이미 올린 저장소가 있다면 `index.html`만 새 파일로 덮어쓰면 됩니다.

## 주요 가정

손님 한 분당 온수 20L, 급수 20°C, 사용 40°C, 온수기 저장 60°C, 전기 180원/kWh, 전력배출계수 0.4173kg CO2eq/kWh(2023년), 저장식 온수기 대기손실 하루 1.2kWh. 회수 출력(인라인 1.5kW, 클램프온 0.3kW)은 가정값이며 실기기 측정으로 보정해야 합니다.
