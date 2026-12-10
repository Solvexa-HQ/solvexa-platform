# 🚀 Solvexa-HQ | Cloud Education & Practice Platform Team

> **실전 시험·개발 환경의 제약을 클라우드와 인터랙티브 UX로 해결하는 차세대 교육 플랫폼(EdTech) 팀**  
> **Solvexa-HQ**는 단순한 문제 은행을 넘어, 학습자가 **직접 코드를 실행·검증하고 태블릿으로 필기하며 풀이 행동 데이터를 통해 자신의 약점을 진단받는 실전형 교육 플랫폼**을 구축합니다.

---

## 🗺️ Solvexa-HQ 전체 교육 플랫폼 포트폴리오 맵

Solvexa-HQ의 모든 프로젝트는 **모듈화 · 보안 격리 · 저비용 클라우드(단일 AWS 프리티어 EC2 멀티 프로젝트 Nginx 공존 + Serverless CDN)** 원칙 아래 운영됩니다.

```mermaid
flowchart TD
    HQ["🏢 Solvexa-HQ\n(차세대 실전형 교육 플랫폼 팀)"]

    subgraph PJ1["💻 Project 1: 클라우드 웹 코딩 교육 플랫폼"]
        P1["Phase 1: Web IDE & 문제 풀이\n(Solvexa-HQ/cloud-web-ide)"]
        P2["Phase 2: Redis Queue 백엔드 & 샌드박스\n(Solvexa-HQ/cloud-ide-backend)"]
        P3["Phase 3: 채점·검증 프로세스 설계\n(Solvexa-HQ/code-judge-engine)"]
        P1 <--> P2
        P3 -.-> P1
        P3 -.-> P2
    end

    subgraph PJ2["📝 Project 2: PSAT 전 과목 태블릿 실전 풀이 플랫폼"]
        PSAT["언어논리·자료해석·상황판단 28문항\niPad·Galaxy Tab 펜 필기 & 약점 대시보드\n(Solvexa-HQ/psat-study-platform)"]
    end

    HQ --> PJ1
    HQ --> PJ2
```

| 프로젝트 | 분야 | 핵심 레포지토리 | 주요 기술 스택 | 진행 상태 |
| :---: | :--- | :--- | :--- | :---: |
| **Project 1** | **코딩 교육 · 알고리즘 실습** | [`cloud-web-ide`](https://github.com/Solvexa-HQ/cloud-web-ide) · [`cloud-ide-backend`](https://github.com/Solvexa-HQ/cloud-ide-backend) · [`code-judge-engine`](https://github.com/Solvexa-HQ/code-judge-engine) | React, FastAPI, Redis Queue, Docker Sandbox, Supabase | 🟢 **운영 및 고도화 중 (`v2.0`)** |
| **Project 2** | **PSAT 전 과목 · 태블릿 학습** | [`psat-study-platform`](https://github.com/Solvexa-HQ/psat-study-platform) | React 19 (TS), HTML5 Canvas (`PointerEvent`), Recharts, Spring Boot 3.4 (JDBC), PostgreSQL (JSONB), CloudFront | 🟢 **운영 배포 완료 (`v0.7`)** |

---

# 💻 Project 1. 클라우드 웹 코딩 플랫폼 (Cloud Coding Platform)

> **언제 어디서나 코드를 작성하고, 문제를 풀고, 격리된 클라우드 샌드박스에서 안전하게 실행·검증하는 웹 코딩 플랫폼**  
> **Solvexa-HQ**는 프론트엔드(Phase 1), 백엔드 실행 인프라(Phase 2), 채점·검증 프로세스 설계(Phase 3)를 **3개의 독립 레포지토리**로 분리하여 모듈화·보안·확장성을 확보합니다.

### 📌 Project 1 레포지토리 구성

| 단계 | 프로젝트 구분 | 레포지토리 링크 | 핵심 요약 | 진행 상태 |
| :---: | :--- | :--- | :--- | :---: |
| **Phase 1** | **Web IDE & 코딩 문제 UI (Frontend)** | **[Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)** | 프로그래머스 스타일 3분할 에디터, 코딩 문제 20종, **원클릭 예제 채점(PASS/FAIL) & 풀이 완료(✅)**, Redis 큐 비동기 폴링·대기 순번, `stdin`/실행시간, Supabase 정규화 DB | 🟢 **운영 및 고도화 중 (v2.0)** |
| **Phase 2** | **백엔드 실행 서버 & 인프라 (Backend)** | **[Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)** | **Redis FIFO Queue + 독립 Sandbox Worker**, 4개 언어 비루트 Docker 샌드박스, JWT 검증, EC2 자원 다이어트(91MB), 깡통 서버 & **멀티 프로젝트 Nginx 라우팅 가이드** | 🟢 **운영 및 고도화 완료 (v2.0)** |
| **Phase 3** | **코딩 검증 프로세스 설계 (Judge Docs)** | **[Solvexa-HQ/code-judge-engine](https://github.com/Solvexa-HQ/code-judge-engine)** | Stage 1(기초 출력 비교) → Stage 2(테스트 하네스 검증) → Stage 3(Redis 비동기 채점 큐 기반 구축 완료) 아키텍처, 6대 판정 코드 기준 및 제출 DB 확장 설계 문서 | 🟢 **Stage 1·3 기반 적용 완료** |

### 1) Phase 1: Cloud Web IDE & 문제 풀이 (`Solvexa-HQ/cloud-web-ide`)
- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)**
- **핵심 구현 사항**:
  - **프로그래머스 스타일 3분할 UI & 모바일 대응**: 데스크톱 드래그 리사이즈 3분할 + 모바일 왼쪽 상단 `문제` 확장 토글 드로어, 코딩테스트 문제 20종(Lv.1~Lv.3) 제공
  - **원클릭 예제 채점 & 풀이 완료(✅) 기록**: 문제별 기댓값과 출력값을 1:1 정규화 비교하여 `PASS/FAIL` 리포트를 표시하고, 통과 시 해결률(`N / 20`) 및 완료 배지(로컬 + Supabase `solved_problems`) 기록
  - **표준 입력(`stdin`) & 비동기 큐 폴링**: `[실행 결과]` / `[입력값 (stdin)]` 탭 전환, Redis 대기 순번(`#N`), 종료 상태 배지 및 실행 시간(`ms`) 표시
  - **정규화 DB & 자동 배포**: Supabase 5대 테이블 정규화 + RLS, GitHub Actions AWS S3 자동 배포 및 24시간 Keep-Alive 스케줄러

### 2) Phase 2: 백엔드 실행 서버 & 인프라 관리 (`Solvexa-HQ/cloud-ide-backend`)
- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)**
- **핵심 구현 사항**:
  - **Redis FIFO Queue + 독립 Worker**: 외부 API 게이트웨이(`was`)에서 Docker 소켓 권한을 제거하고, 독립 `worker`가 FIFO 순차 실행으로 대량 트래픽 시 OOM을 원천 차단 (상주 4종 실측 RAM ~91MB 달성)
  - **4개 언어 격리 샌드박스**: Python 3.11, Java 17, C++ (GCC), Kotlin 1.9 비루트(`65534:65534`) + `read_only` + `cap_drop ALL` + `network_disabled` 격리 실행 및 `stdin` 파이핑
  - **백엔드 보안 하드닝**: Supabase JWT 서버 측 검증(`401`), 분당 15회 Redis 분산 Rate Limit(`429`), 환경변수(`CODE_B64`, `STDIN_B64`) 기반 Command Injection 원천 차단
  - **인프라 구축 가이드 (`docs/`)**: [깡통 Ubuntu 서버 A-to-Z 구축 가이드](https://github.com/Solvexa-HQ/cloud-ide-backend/blob/main/docs/SERVER_SETUP_GUIDE.md) 및 [1대 EC2 멀티 프로젝트 Nginx 라우팅 가이드](https://github.com/Solvexa-HQ/cloud-ide-backend/blob/main/docs/MULTI_PROJECT_NGINX_GUIDE.md) 완비

### 3) Phase 3: 코딩 검증 프로세스 설계 (`Solvexa-HQ/code-judge-engine`)
- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/code-judge-engine](https://github.com/Solvexa-HQ/code-judge-engine)**
- **핵심 설계 문서 (`docs/`)**:
  - [1. 채점 프로세스 진화 아키텍처 (Stage 1 기초 출력 대조 → Stage 2 테스트 하네스 → Stage 3 비동기 채점 큐)](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/EVALUATION_ARCHITECTURE.md)
  - [2. 채점 판정 기준(AC/WA/TLE/MLE/RE/CE) 및 안티-치팅 정책](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/VERDICT_CRITERIA.md)
  - [3. 채점·제출 이력 데이터베이스 확장 ERD 설계안](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/SUBMISSION_DB_DESIGN.md)

---

# 📝 Project 2. PSAT 전 과목 실전 풀이 & 태블릿 필기 샌드박스 (`Solvexa-HQ/psat-study-platform`)

> **아이패드(Apple Pencil) · 갤럭시 탭(S Pen) 수험생을 위한 PSAT 전 과목(언어논리 · 자료해석 · 상황판단) 실전 풀이, 저지연 펜 필기, 어림산 검증 및 약점 진단 웹 플랫폼**  
> 종이 시험지와 일반 PDF 필기 앱의 한계를 넘어, **통계표 직접 하이라이트 + 스타일러스 팜 리젝션 필기 + 행동 로그 수집 + Recharts 약점 진단 + 에빙하우스 오답 복습 큐**를 하나의 태블릿 워크스페이스에 통합했습니다.

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/psat-study-platform](https://github.com/Solvexa-HQ/psat-study-platform)** (`v0.7` AWS CloudFront HTTPS · EC2 · Supabase 운영 배포 완료)
- **핵심 구현 완료 사항**:
  - **PSAT 3과목 28문항 기출 은행 & 탐색기**: 2026년 7급 전 과목(언어논리 5 · 자료해석 7 · 상황판단 5) 및 2025·2024·2023 기출을 과목별·연도별·시험 종류별·유형별로 필터링 및 묶어보기 지원
  - **태블릿 스타일러스 네이티브급 UX**: `PointerEvent.pointerType`으로 **펜(`pen`)과 손가락(`touch`)을 자동 분리**하여 팜 리젝션·120Hz `getCoalescedEvents` + `perfect-freehand` 저지연 필기, 정규화 비율 좌표 복원 및 통계표 행/열 하이라이트 동시 제공
  - **실전 모드 vs 복습 모드(어림산 검증기)**: 2분 30초 경고 타이머·선지 `O/X/?` 소거·자유 필기 계산 패드로 실전 시험을 재현하고, 채점 후 복습 모드에서 실전 필기 복원 및 두 셀 클릭 기반 정확한 증감률(%)·비중·배수 검증
  - **Recharts 약점 진단 대시보드 & 에빙하우스 복습 큐**: 자료 유형·11개 추론/계산 유형별 정답률과 150초 목표선 비교 시각화('시간 잡아먹는 취약 유형' 자동 경고) + `1→3→7→14→30일` 에빙하우스 복습 스케줄러 API·UI
  - **경량 Spring Boot 3.4 & 프리티어 0원 공존 인프라**: Hibernate를 제외한 Spring JDBC + `UseSerialGC` 튜닝 + GitHub Actions/GHCR 원격 빌드로 기존 Project 1 EC2 위에서 **실측 `152 MiB / 320 MiB`** 안정 공존 달성, 프론트엔드는 AWS S3 + CloudFront HTTPS 자동 배포
- **상세 문서 (`docs/`)**:
  - [1. 제품 기능 명세 및 태블릿 펜 UX (`docs/PRODUCT_SPEC.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/PRODUCT_SPEC.md)
  - [2. 정규화 DB(JSONB) 및 정답/필기 수직 분할 보안 설계 (`docs/DATABASE_SCHEMA.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/DATABASE_SCHEMA.md)
  - [3. 경량 Spring Boot 3 · EC2 공존 & CloudFront 인프라 (`docs/INFRA_AND_DEPLOYMENT.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/INFRA_AND_DEPLOYMENT.md)
  - [4. 트러블슈팅 가이드 (`docs/TROUBLESHOOTING.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/TROUBLESHOOTING.md)
  - [5. 협업 및 로컬 개발 가이드 (`docs/COLLABORATION_GUIDE.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/COLLABORATION_GUIDE.md)
  - [6. 단계별 개발 로드맵 (`docs/ROADMAP.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/ROADMAP.md)
  - [7. 변경 이력 (`docs/CHANGELOG.md`)](https://github.com/Solvexa-HQ/psat-study-platform/blob/main/docs/CHANGELOG.md)
