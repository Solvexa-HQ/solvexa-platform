# 🚀 Solvexa-HQ | Cloud Coding Platform Project

> **언제 어디서나 코드를 작성하고, 문제를 풀고, 격리된 클라우드 샌드박스에서 안전하게 실행·검증하는 웹 코딩 플랫폼**  
> **Solvexa-HQ**는 프론트엔드, 백엔드 실행 인프라, 자동 채점 엔진을 **3단계 레포지토리**로 분리하여 모듈화·보안·확장성을 확보합니다.

---

## 📌 전체 프로젝트 구조 (Repository Map)

각 단계별 레포지토리 링크를 클릭하면 소스 코드와 상세 기술 문서를 확인하실 수 있습니다.

```mermaid
flowchart LR
    MAIN["🏢 Solvexa-HQ\n(메인 프로젝트 허브)"]
    P1["💻 Phase 1: Web IDE & 문제 풀이\n(Solvexa-HQ/cloud-web-ide)"]
    P2["🛡️ Phase 2: 백엔드 & Docker 샌드박스\n(Solvexa-HQ/cloud-ide-backend)"]
    P3["⚙️ Phase 3: 코딩 검증 프로세스\n(기획 및 예정)"]

    MAIN --> P1
    MAIN --> P2
    MAIN --> P3
    P1 -->|"JWT 인증 · 코드/stdin 전송"| P2
    P2 -.->|"향후 다중 테스트케이스 채점 확장"| P3
```

| 단계 | 프로젝트 구분 | 레포지토리 링크 | 핵심 요약 | 진행 상태 |
| :---: | :--- | :--- | :--- | :---: |
| **Phase 1** | **Web IDE & 코딩 문제 UI (Frontend)** | **[Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)** | 모바일(폴더블)·PC 대응 프로그래머스 스타일 3분할 에디터, 코딩 문제 20종 검색/풀이, `stdin` 입력 및 실행 시간 표시, Supabase 정규화 DB(RLS) | 🟢 **운영 및 고도화 중 (v1.8)** |
| **Phase 2** | **백엔드 실행 서버 & 인프라 (Backend)** | **[Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)** | AWS EC2 FastAPI WAS, 4개 언어(Python/Java/C++/Kotlin) 비루트·읽기전용 Docker 샌드박스, JWT 검증, Rate Limit, Nginx HTTPS & DuckDNS 인프라 관리 | 🟢 **레포지토리 분리 완료 (v1.0)** |
| **Phase 3** | **코딩 검증 프로세스 (Judge Engine)** | *(레포지토리 생성 예정)* | 비공개 다중 테스트케이스 자동 채점, 정밀 시간/메모리 제한 측정 및 채점 큐 파이프라인 | 🟡 **기획 단계 (틀 구성)** |

---

## 💻 Phase 1: Cloud Web IDE & 문제 풀이 (`Solvexa-HQ/cloud-web-ide`)

기존에 별도 단계로 기획했던 코딩 문제 탐색·풀이 UI를 1단계 Web IDE에 통합하여, 하나의 워크스페이스에서 문제 열람부터 코드 작성·실행·저장까지 완결하도록 구축했습니다.

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)**
- **핵심 구현 사항**:
  - **프로그래머스 스타일 3분할 UI & 모바일 대응**: 데스크톱 드래그 리사이즈 3분할 + 모바일 왼쪽 상단 `문제` 확장 토글 드로어, 코딩테스트 문제 20종(Lv.1~Lv.3) 검색 및 4개 언어 기본 코드 제공
  - **표준 입력(`stdin`) & 실행 메타데이터**: `[실행 결과]` / `[입력값 (stdin)]` 탭 전환, 종료 상태 배지(성공/오류/시간 초과) 및 실행 시간(`ms`) 표시
  - **정규화 DB & 보안**: Supabase 4대 테이블(`profiles`, `languages`, `code_files`, `code_contents`) 정규화(1NF~3NF) + RLS 수직 분할 + DB `CHECK` 제약
  - **CI/CD 자동 배포 & 운영 자동화**: GitHub Actions 기반 AWS S3 자동 동기화, CloudFront(HTTPS), 24시간 Supabase Keep-Alive 스케줄러
- **상세 기술 문서 (`docs/`)**:
  - [1. 시스템 아키텍처 및 내부 동작 상세](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/ARCHITECTURE.md)
  - [2. 데이터베이스 정규화(1NF~3NF) 및 ERD 구조도](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/DATABASE_SCHEMA.md)
  - [3. 다층 보안 아키텍처 및 취약점 대응 가이드](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/SECURITY.md)
  - [4. 인프라 운영 및 S3/CloudFront/EC2 배포 가이드](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/INFRA_AND_DEPLOYMENT.md)
  - [5. 트러블슈팅 기록](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/TROUBLESHOOTING.md)
  - [6. 버전별 상세 변경 이력 (v1.0 ~ v1.8)](https://github.com/Solvexa-HQ/cloud-web-ide/blob/main/docs/CHANGELOG.md)

---

## 🛡️ Phase 2: 백엔드 실행 서버 & 인프라 관리 (`Solvexa-HQ/cloud-ide-backend`)

AWS EC2 인스턴스 내부에만 의존하던 코드 실행 서버와 Docker/Nginx/DuckDNS 인프라 구성을 독립 레포지토리로 분리하여 보안성과 재현성을 확보했습니다.

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)**
- **핵심 구현 사항**:
  - **다중 언어 격리 샌드박스**: Python 3.11, Java 17 (OpenJDK), C++ (GCC), Kotlin 1.9 전용 컨테이너 실행 및 `stdin` 파이핑·실행 시간(`ms`) 측정
  - **강력한 백엔드 보안 하드닝**: Supabase JWT 토큰 서버 측 검증(`401`), 사용자별 분당 15회 Rate Limiting(`429`), 환경변수(`CODE_B64`, `STDIN_B64`) 기반 OS Command Injection 원천 차단
  - **최소 권한 Docker 컨테이너**: 비루트(`65534:65534`), 읽기 전용 루트(`read_only`), `cap_drop ALL`, `no-new-privileges`, `network_disabled`, 출력 `64KB` 절삭
  - **인프라 코드화**: `Dockerfile`, `jvm-sandbox/Dockerfile`, `docker-compose.yml`(`.env` 시크릿 분리), `nginx.conf.example` 관리

---

## ⚙️ Phase 3: 코딩 검증 프로세스 제작 (Outline)

> *Phase 1(Web IDE/문제 UI) 및 Phase 2(격리 실행 백엔드) 완성 이후 착수 예정인 자동 채점 단계입니다.*

- **목표**: Phase 2의 Docker 격리 실행 엔진을 확장하여 다중 비공개 테스트케이스를 자동 대조하고 정오답(AC/WA/TLE/MLE)을 판정하는 채점 파이프라인 구축
- **예정 범위**: 문제별 테스트케이스 DB 연동, 비동기 채점 작업 큐, 정밀 메모리/시간 측정 및 제출 이력 관리
