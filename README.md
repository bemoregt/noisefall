# NoiseFall — 눈으로 보는 소음 측정기

Mac 마이크로 주변 소음을 받아, SDR 라디오 앱처럼 **위에는 실시간 신호파형, 아래에는 무지개색 waterfall**로 보여주는 작은 macOS 앱입니다.

![NoiseFall 화면](docs/assets/screenshot-dark.jpg)

- 현재 dBA · 최소 · 평균(Leq) · 최대 · dBZ · 가장 센 주파수
- 시작하면 색 범위가 주변 소음에 자동으로 맞춰집니다.
- 로그/선형 주파수 축, Peak hold, 마우스 위치의 주파수·세기 표시
- 테마 3종: 밝게 · 어둡게 · 크리스마스
- 화면은 PNG로, 1초 단위 소음 기록은 CSV로 저장
- 소리는 녹음하거나 전송하지 않습니다.

## 설치

```bash
brew install --cask bemoregt/tap/noisefall
```

(Apple Silicon / Intel 유니버설 빌드, macOS 14 Sonoma 이상)

```bash
open -a NoiseFall
```

처음 실행하면 마이크 권한을 허용해 주세요.

## dB 값에 대해

Mac 마이크는 교정되어 있지 않으므로 표시되는 dB는 **추정치**입니다. 소음계와 같은 값이 나오도록 `보정` slider를 맞춰 쓰세요. 법적·안전상의 판정에는 사용할 수 없습니다.

## 랜딩 페이지

https://bemoregt.github.io/noisefall/
