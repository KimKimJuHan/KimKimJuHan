## 김주한 · 클라우드·인프라 엔지니어 지망

졸업작품을 AWS 서버에 직접 올려 실제 도메인으로 약 3개월간 운영했습니다. 군에서는 정보보호병으로 PC·네트워크 문의를 해결하고 서버 백업과 보안 장비 로그 확인을 맡았습니다. 지금은 교육과정 팀 프로젝트에서 AI 추론 서버를 만들고 있습니다.

| | |
|---|---|
| 서버·배포 | Linux(Ubuntu), AWS EC2, Docker Compose, Nginx, GitHub Actions |
| 개발 | Python, FastAPI, Node.js, Shell Script, Git |
| 자격증 | 리눅스마스터 2급 |
| 연락 | wngks37@gmail.com |

---

## 프로젝트

### [AuraProject](https://github.com/KimKimJuHan/AuraProject): 게임 가격 비교·추천 서비스
`2025.10 ~ 2026.06` · 졸업작품 · 3인 팀, 팀장 (설계·백엔드·서버 구성과 배포)

판매처마다 다른 게임 가격을 모아 보여 주고 취향에 맞는 게임을 추천합니다.

- AWS EC2에 Nginx, 프론트엔드, 백엔드를 Docker Compose로 나눠 올리고 HTTPS를 적용했습니다.
- 코드를 올리면 GitHub Actions가 서버에 접속해 새 버전으로 교체합니다.
- 사이트 전체에 502 오류가 났을 때 백엔드 로그와 Nginx 로그를 차례로 따라가 원인 두 가지를 찾아 고쳤습니다.
- 서버 메모리가 부족해 배포가 실패한 문제는 프론트엔드 빌드 설정을 바꿔 해결했습니다.

`AWS EC2` `Docker Compose` `Nginx` `GitHub Actions` `Node.js` `MongoDB`

### [김치 이물 검사 서비스](https://github.com/kimss5328-max/4_Vison): AI 추론 서버 담당
`2026.10 ~` · 교육과정 · 5인 팀, 진행 중

사진을 올리면 이물을 찾아 정상·불량을 판정하는 웹 서비스입니다. 웹 서버가 보낸 사진을 받아 검출 결과를 돌려주는 FastAPI 서버를 맡았습니다.

- 검사 요청 번호를 로그에 남겨, 한 건이 웹 서버와 AI 서버에서 어떻게 처리됐는지 이어서 볼 수 있습니다.
- AI 서버 상태 확인의 제한 시간을 줄이고, 화면에 전달되는 메시지에 오류 코드를 넣었습니다.

`Python` `FastAPI` `YOLO` `Docker Compose`

### [Vision Action Platform](https://github.com/KimKimJuHan/Vision-action-platform): 동작 인식 웹 서비스
`2026.11` · 교육과정 · 개인 저장소에서 시작해 5인 팀으로 확장

영상을 올리면 사람별로 어떤 동작을 했는지 보여 줍니다. 팀에서는 영상을 읽어 관절 위치를 뽑고 동작을 판별하는 부분을 맡았습니다. 분석이 오래 걸려 요청을 먼저 접수하고 뒤에서 처리하는 구조입니다.

`Django` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker Compose`

### 그 밖의 저장소

- [ticketrush](https://github.com/KimKimJuHan/ticketrush): 좌석 100석에 1,000명이 동시에 몰리는 상황을 k6로 재현하고, 잠금 적용 전후를 측정한 예매 서버 (개인, 진행 중)
- [beans-resnet18-fastapi](https://github.com/KimKimJuHan/beans-resnet18-fastapi): 같은 이미지 분류 모델을 동기 API와 작업 큐로 각각 서빙해 응답 시간을 비교한 과제
