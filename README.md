# 최우진 (Woojin Choi) — Portfolio

> **하드웨어·IoT·웹의 동작 원리를 이해하고, 현장(고객)의 불편을 시연 가능한 솔루션으로 연결하는 스마트IoT 전공 인재**

- **전공**: 스마트IoT (공학계열)
- **관심 직군**: 기술영업(SE) · 현장 기술지원(FAE) · 솔루션/고객성공 엔지니어(CE)
- **GitHub**: [https://github.com/W00JIN-Choi](https://github.com/W00JIN-Choi)
- **Email**: ap7981@naver.com

---

## 핵심 강점

1. **하드웨어·통신·센서 작동 원리의 직관적 이해**: ESP32-S3, Raspberry Pi, I2C, PWM, MQTT, CoAP, 250Hz ECG 패치 센서까지 실물 장비와 데이터를 직접 다루며 시스템 전체 흐름을 체득했습니다.
2. **현장·사용자 중심의 문제 정의 및 기획**: 1인 화물기사·화주, 초보 아르바이트 구직자 등 실제 사용자의 불편을 구조화하고, 기술적인 해결책을 이해하기 쉬운 UX와 시연 시나리오로 풀어냅니다.
3. **시연(PoC) 중심의 실행력과 신뢰 기반 소통**: 실시간 API 환경과 가상 시뮬레이션 모드를 분리해 안정적인 데모 환경을 설계하고, AI 도구를 활용해 아이디어를 빠르게 프로토타이핑합니다.

---

## 주요 프로젝트 (5대 핵심 포트폴리오)

> **작성 원칙**: 팀 프로젝트는 전체 배경과 **본인이 직접 담당·설명 가능한 영역**을 명확히 구분해 기재했습니다.

| # | 프로젝트 | 유형 | 핵심 기술 / 키워드 | 본인 역할 및 핵심 내용 | 바로가기 |
| :-: | :--- | :---: | :--- | :--- | :---: |
| **01** | **스마트 윈도우 & 가상 공기청정기** | 개인 | `ESP32-S3` `MQTT` `Node.js` `MongoDB` `Socket.io` `Java` | OpenAPI 429 방어 캐싱·Fallback, **실시간↔가상 시뮬레이션 모드** 전환, 실물 서보·LCD 제어 | [IoTNetwork](https://github.com/W00JIN-Choi/IoTNetwork) |
| **02** | **조도센서 기반 스마트 커튼 개폐 장치** | 개인 | `Raspberry Pi` `I2C` `PWM` `CoAP` `Java Swing` | GY-30·LCD I2C 버스 공유, SG90 PWM 각도 제어, CoAP(GET/PUT/Observe) 원격·자동 제어 | [EmbeddedSystem](https://github.com/W00JIN-Choi/EmbeddedSystem) |
| **03** | **FreightOn — 화물운송 중개 플랫폼** | 팀 (5인) | `서비스 기획` `UX 설계` `JWT/HttpOnly` `AI 프로토타이핑` | **화주·1인 차주·관리자 3자 구조 기획**, 사용자 불편 개선 UX, 토큰·쿠키 보안 원리 이해 및 AI 프로토타이핑 | [상세 보기](./projects/freighton/README.md) · [팀 레포](https://github.com/gmeag01/FreightShippingPlatformProject-) |
| **04** | **Hi-Cardi ECG 생체신호 상태 분류** | 개인 | `Hi-Cardi(250Hz)` `Python` `신호 전처리` `ML` | 패치 이탈·움직임·중복 패킷 정제, **1:1 Delta 정규화**, 세션 Hold-out, S5 피로 역전 현상 원인 규명 | [wearable-device-ml](https://github.com/W00JIN-Choi/wearable-device-ml) |
| **05** | **서울 아르바이트 성향 추천 서비스** | 팀 (4인) | `서비스 기획` `K-Means` `성향 매칭` | 초보 구직자 필터 피로 해결을 위한 **MBTI형 성향 질문 → K-Means 4대 유형 매칭** 기획 | [상세 보기](./projects/alba-recommend/README.md) · [서비스](https://alba-recommend.vercel.app/) |

---

## 시연 영상 (Demo Videos)

> GitHub 웹 편집창(Edit `README.md`)에서 10MB 이하 `.mp4` 파일을 아래에 드래그 앤 드롭하면 페이지 안에서 바로 재생됩니다.

- **스마트 윈도우 & 가상 공기청정기 (ESP32-S3 · MQTT)**: *(여기에 `.mp4` 드래그 앤 드롭)*
- **조도센서 스마트 커튼 개폐 장치 (Raspberry Pi · CoAP)**: *(여기에 `.mp4` 드래그 앤 드롭)*

---

## 기술 이해 및 활용 스택

| 영역 | 주요 기술 및 도구 |
| :--- | :--- |
| **Hardware & Embedded** | ESP32-S3, Raspberry Pi, I2C(GY-30 · LCD 16×2), SG90 Servo(PWM), Hi-Cardi ECG(250Hz) |
| **IoT & Communication** | MQTT(Mosquitto · Paho · PubSubClient), CoAP(GET/PUT/Observe), Socket.io, REST API |
| **Software & Data** | Python(전처리·시각화·ML 기초), Java, Node.js, MongoDB, JWT · HttpOnly Cookie 보안 원리 |
| **Prototyping & Collaboration** | Git/GitHub, AI 기반 빠른 프로토타이핑, 시스템 아키텍처·시연(PoC) 설계 |

---

## 기타 학습 및 탐구 (Other Explorations)

<details>
<summary>펼쳐서 보기 (학부 기초·탐구 프로젝트)</summary>

- **호텔 예약 취소 예측 데이터 분석 (R · 빅데이터개론 팀 프로젝트)**: Kaggle 호텔 예약 데이터(36,725건) 대상 EDA, Wilcoxon/Chi-square 통계 검정, Logistic Regression · Decision Tree · Random Forest 모델 성능 비교
- **Unity 기반 미니 게임 제작 (학부 실습)**: 3D 엔진 기초 및 이벤트 기반 인터랙션 구조 학습

</details>
