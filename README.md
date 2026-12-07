## 멈추지 않는 서비스를 만드는 인프라 운영을 준비하고 있습니다 👋

클라우드·IT 인프라 운영 엔지니어를 목표로 공부하고 있습니다.

- ☁️ **직접 운영**: AWS EC2 + Docker Compose로 졸업작품 서비스를 약 3개월 운영하며 메모리 부족·배포 실패를 해결
- ⚙️ **자동화**: GitHub Actions와 셸 스크립트로 배포·데이터 수집을 자동화
- 🔐 **보안 습관**: 사이버보안 관제 18개월 교대근무 — 차단 정책 반영, 모니터링·보고, 백업·초동 조치

`AWS EC2` `Docker Compose` `Nginx` `Linux` `GitHub Actions` · `Node.js` `Spring Boot` `Django` `FastAPI` · `PostgreSQL` `MongoDB` `Redis` `Celery` · `Prometheus` `Grafana` `k6`

📜 리눅스마스터 2급 · 📧 wngks37@gmail.com

---

## 📂 Projects

### 🎮 [AuraProject](https://github.com/KimKimJuHan/AuraProject) — 게임 추천 서비스 운영
`개발 약 9개월 · 운영 약 3개월` · 3인 팀 · 팀장(풀스택·인프라)

> **배포·운영** — EC2 한 대에 컨테이너 4개(nginx·certbot·frontend·backend)로 실서비스를 HTTPS로 운영

- GitHub Actions로 **2개월여 동안 155회 배포** (성공 129 · 실패 25)
- **502 장애 진단**: 컨테이너 상태 → 앱 로그 → Nginx 로그 순으로 좁혀 원인 2개(충돌 마커, 프론트 바인딩)를 찾아 해결
- 서버에서 빌드하다 **메모리 부족으로 배포가 실패** → 소스맵 생성 생략 + 힙 상한으로 16분 만에 복구
- 비밀 값은 GitHub Secrets로 분리, 외부 포트는 Nginx만 공개, 로그인은 IP당 15분 20회 제한

`EC2` `Docker Compose` `Nginx` `Let's Encrypt` `GitHub Actions` `Express` `MongoDB Atlas`

### 🎫 [TicketRush](https://github.com/KimKimJuHan/ticketrush) — 동시 접속에도 중복 판매하지 않는 예매 서버 · 🚧 진행 중
`2026.11 ~` · 개인

> **측정 → 원인 확인 → 개선** — 1,000명이 좌석 100석에 동시에 몰리는 상황을 k6로 재현

- 비관적 락 적용 후 **거짓 성공(선점 성공 응답 후 좌석을 빼앗김) 회차당 1~9명 → 0명**
- 응답 시간 목표(p95 0.5초)는 아직 미달 → 원인이 DB 커넥션 풀 대기와 CPU 포화임을 확인, 다음 개선 대상
- Prometheus·Grafana 관측 스택, Testcontainers 통합 테스트, GitHub Actions CI

`Java 21` `Spring Boot` `PostgreSQL` `Redis` `k6` `Prometheus` `Grafana`

### 🏃 [Vision Action Platform](https://github.com/KimKimJuHan/Vision-action-platform) — 동작 인식 웹 서비스 · 교육과정 최종 프로젝트
`2026.11`

> **서비스 구조** — 영상 분석 요청을 Celery로 비동기 처리하고, 결과를 DB에 저장·조회

- Django(웹·API) + FastAPI(AI 추론) + Celery·Redis + PostgreSQL을 Docker Compose로 구성
- 모델 교체를 스크립트 한 줄로 처리, 서비스 코드는 그대로

`Django` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker Compose`

### 🌱 [beans-resnet18-fastapi](https://github.com/KimKimJuHan/beans-resnet18-fastapi) — 이미지 분류 모델 서빙
`2026.11` · 개인 · 교육과정 평가

> **동기 vs 비동기 서빙** — ResNet-18 파인튜닝 모델을 동기 API와 작업 큐 두 방식으로 서빙

`PyTorch` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker`

### 🥬 [조각김치 이물 검출](https://github.com/kimss5328-max/4_Vison) — 데이터 구축 → 검출 모델 · 팀
`2026.10` · 5인 팀 (비전 AI 과정 4조)

> 제조 라인 이미지 900장 · 박스 4,433개를 구축하고 YOLO 검출 모델까지 연결

- 라벨링 도구 제작 참여, **2차 검수**, 라벨링 도구·검출 모듈 **독립 프로그램으로 분리**
- 결과: Precision 0.926 · mAP50 0.889

`YOLO11` `Python` `Git 브랜치 협업`
