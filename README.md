## 김주한 · 클라우드·인프라 엔지니어 지망

서비스를 직접 배포하고, 장애가 나면 로그를 따라가 원인을 찾는 일을 해 왔습니다.

- **운영**: 졸업작품을 AWS EC2 + Docker Compose로 약 3개월 운영 (2026년 4~6월 GitHub Actions 배포 155회)
- **장애 대응**: 502, 컨테이너 재시작 반복, 빌드 메모리 부족을 로그로 원인을 찾아 해결
- **보안 업무**: 사이버보안 관제(CERT) 18개월 교대근무. 차단 정책 반영, 모니터링·보고, 백업과 초동 조치

`AWS EC2` `Docker Compose` `Nginx` `Linux` `GitHub Actions` · `Node.js` `Spring Boot` `Django` `FastAPI` · `PostgreSQL` `MongoDB` `Redis`

리눅스마스터 2급 · wngks37@gmail.com

---

## Projects

### [AuraProject](https://github.com/KimKimJuHan/AuraProject): 게임 추천 서비스 운영
`2025.10 ~ 2026.06` · 졸업작품 3인 팀 · 팀장 (백엔드·인프라)

EC2 한 대에 컨테이너 4개(nginx·certbot·frontend·backend)를 올려 HTTPS로 운영했습니다.

- 502 장애: 컨테이너 상태 → 앱 로그 → Nginx 로그 순으로 좁혀 원인 2개(병합 충돌 마커, 프론트 바인딩)를 찾아 해결
- 서버에서 이미지를 빌드하다 메모리가 부족해 배포 실패 → 소스맵 생성 생략과 힙 상한으로 해결
- 강제 푸시로 서버의 `git pull`이 실패한 뒤, 서버를 원격 기준으로 맞추는 배포 방식과 브랜치·PR 작업으로 전환
- 외부 포트는 Nginx만 공개, 비밀 값은 GitHub Secrets, 로그인은 IP당 15분 20회 제한

`EC2` `Docker Compose` `Nginx` `Let's Encrypt` `GitHub Actions` `Express` `MongoDB Atlas`

### [TicketRush](https://github.com/KimKimJuHan/ticketrush): 동시 예매 서버 (진행 중)
`2026.11 ~` · 개인

1,000명이 좌석 100석에 동시에 몰리는 상황을 k6로 재현하고, 측정 → 원인 확인 → 개선 순서로 기록하고 있습니다.

- 잠금 없이 측정하면 회차당 1~9명이 "선점 성공" 응답을 받고도 좌석을 빼앗김 → 비관적 락 적용 후 0명
- 응답 시간 목표(p95 0.5초)는 아직 못 맞춤. 병목이 행 잠금이 아니라 DB 커넥션 풀과 CPU라는 것까지 확인
- 가끔만 실패하던 테스트의 원인을 PostgreSQL 동작(트랜잭션 안 `pg_stat_activity` 스냅샷)까지 추적해 수정

`Java 21` `Spring Boot` `PostgreSQL` `Redis` `k6` `Prometheus` `Grafana`

### [Vision Action Platform](https://github.com/KimKimJuHan/Vision-action-platform): 동작 인식 웹 서비스
`2026.11` · 교육과정 최종 프로젝트 (팀 작업의 기반 코드)

영상 분석 요청을 Celery로 비동기 처리하고 결과를 DB에 저장합니다. Django(웹·API), FastAPI(추론), Celery·Redis, PostgreSQL을 Docker Compose로 구성했습니다.

`Django` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker Compose`

### [beans-resnet18-fastapi](https://github.com/KimKimJuHan/beans-resnet18-fastapi): 이미지 분류 모델 서빙
`2026.11` · 개인 · 교육과정 평가

같은 ResNet-18 모델을 동기 API와 작업 큐(Celery) 두 방식으로 서빙해 비교했습니다.

`PyTorch` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker`

### [조각김치 이물 검출](https://github.com/kimss5328-max/4_Vison): 데이터 구축 → 검출 모델
`2026.10` · 5인 팀 (비전 AI 과정 4조)

제조 라인 이미지 900장, 박스 4,433개를 구축하고 YOLO 검출 모델까지 연결했습니다. 라벨링 도구 제작에 참여하고 2차 검수를 맡았으며, 라벨링 도구와 검출 모듈을 별도 프로그램으로 분리했습니다. 팀 결과는 Precision 0.926, mAP50 0.889입니다.

`YOLO11` `Python` `Git 브랜치 협업`
