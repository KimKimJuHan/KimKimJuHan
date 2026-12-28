<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="김주한, 클라우드·인프라 엔지니어 지망">
</picture>
</p>

서버와 네트워크 운영으로 시작해, 배포 자동화와 모니터링까지 맡는 DevOps 엔지니어로 성장하고 싶습니다.

- **서버 운영**: 졸업작품을 AWS에 올려 실제 도메인으로 운영하고, 장애가 나면 로그를 따라가 원인을 찾았습니다.
- **사용자 지원과 보안**: 군에서 정보보호병으로 PC·네트워크 문의를 해결하고, 서버 백업과 보안 장비 로그 확인을 맡았습니다.
- **지금 하는 일**: 교육과정 팀 프로젝트에서 AI 추론 서버를 만들고 있습니다.

리눅스마스터 2급 · [wngks37@gmail.com](mailto:wngks37@gmail.com)

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" width="100%" alt="서버·배포: Linux, AWS EC2, Docker, Nginx, GitHub Actions. 개발: Python, FastAPI, Node.js, Shell Script, Git">
</picture>
</p>

## 대표 프로젝트: [AuraProject](https://github.com/KimKimJuHan/AuraProject)

판매처마다 다른 게임 가격을 모아 보여 주고 취향에 맞는 게임을 추천하는 웹 서비스입니다.<br>
2025.10 ~ 2026.06 · 졸업작품 3인 팀 · 팀장 (설계, 백엔드, 서버 구성과 배포)

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" width="100%" alt="사용자 요청은 AWS EC2의 Nginx를 거쳐 프론트엔드와 백엔드로 가고, 백엔드는 MongoDB Atlas를 사용합니다. 코드를 올리면 GitHub Actions가 서버에 접속해 새 버전으로 교체합니다.">
</picture>
</p>

약 3개월간 운영할 때의 구성입니다. 외부에는 Nginx만 열고, 접속 정보는 코드 저장소에서 분리했습니다.

**운영하면서 해결한 문제**

| 문제 | 어떻게 확인했나 | 조치 |
|---|---|---|
| 사이트 전체가 502 오류 | 백엔드 로그에서 코드 오류를 찾아 고친 뒤에도 그대로여서, Nginx 로그로 프론트엔드 연결이 거부된 것까지 확인 | 코드 오류와 프론트엔드 연결 설정을 모두 수정 |
| 배포가 중간에 실패 | 서버에서 화면을 빌드하는 순간 메모리가 부족한 것을 확인 | 필요 없는 파일 생성을 끄고 빌드 메모리를 제한 |

[코드와 자세한 설명](https://github.com/KimKimJuHan/AuraProject) · [API 명세](https://github.com/KimKimJuHan/AuraProject/blob/main/docs/API.md) · [DB 명세](https://github.com/KimKimJuHan/AuraProject/blob/main/docs/DATABASE.md)

## 팀 프로젝트

| 프로젝트 | 맡은 일 | 기술 |
|---|---|---|
| [**김치 이물<br>검사 서비스**](https://github.com/kimss5328-max/4_Vison)<br>2026.10 ~ 진행 중<br>5인 팀 | 사진에서 이물을 찾아 결과를 돌려주는 AI 추론 서버. 요청 번호를 로그에 남겨 검사 한 건을 웹 서버부터 AI 서버까지 이어서 볼 수 있게 했습니다. | Python, FastAPI, YOLO, Docker Compose |
| [**동작 인식<br>웹 서비스**](https://github.com/KimKimJuHan/Vision-action-platform)<br>2026.11<br>5인 팀 | 영상을 읽어 관절 위치를 뽑고 동작을 판별하는 부분. 개인 저장소에서 만든 코드가 팀 작업의 바탕이 됐습니다. | Django, FastAPI, Celery, Docker Compose |

## 그 밖의 저장소

- [ticketrush](https://github.com/KimKimJuHan/ticketrush): 좌석 100석에 1,000명이 동시에 몰리는 상황을 재현하고 측정한 예매 서버 (개인, 진행 중)
- [beans-resnet18-fastapi](https://github.com/KimKimJuHan/beans-resnet18-fastapi): 같은 이미지 분류 모델을 두 방식으로 서빙해 응답 시간을 비교한 과제
