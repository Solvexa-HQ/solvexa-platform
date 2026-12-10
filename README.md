# 🚀 Solvexa-HQ | Cloud Coding Platform Project

> **언제 어디서나 코드를 작성하고, 문제를 풀고, 격리된 클라우드 샌드박스에서 안전하게 실행·검증하는 웹 코딩 플랫폼**  
> **Solvexa-HQ**는 프론트엔드(Phase 1), 백엔드 실행 인프라(Phase 2), 채점·검증 프로세스 설계(Phase 3)를 **3개의 독립 레포지토리**로 분리하여 모듈화·보안·확장성을 확보합니다.

---

## 📌 전체 프로젝트 구조 (Repository Map)

각 단계별 레포지토리 링크를 클릭하면 소스 코드와 상세 기술 문서(`docs/`)를 확인하실 수 있습니다.

```mermaid
flowchart LR
    MAIN["🏢 Solvexa-HQ\n(메인 프로젝트 허브)"]
    P1["💻 Phase 1: Web IDE & 문제 풀이\n(Solvexa-HQ/cloud-web-ide)"]
    P2["🛡️ Phase 2: 백엔드 & Docker 샌드박스\n(Solvexa-HQ/cloud-ide-backend)"]
    P3["⚖️ Phase 3: 채점·검증 프로세스 설계\n(Solvexa-HQ/code-judge-engine)"]

    MAIN --> P1
    MAIN --> P2
    MAIN --> P3
    P1 -->|"JWT 인증 · 코드/stdin 전송"| P2
    P3 -.->|"채점 기준 · 테스트 하네스 설계 반영"| P1
    P3 -.->|"비공개 테스트 검증 아키텍처 반영"| P2
```

| 단계 | 프로젝트 구분 | 레포지토리 링크 | 핵심 요약 | 진행 상태 |
| :---: | :--- | :--- | :--- | :---: |
| **Phase 1** | **Web IDE & 코딩 문제 UI (Frontend)** | **[Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)** | 프로그래머스 스타일 3분할 에디터, 코딩 문제 20종, **원클릭 예제 채점(PASS/FAIL) & 풀이 완료(✅)**, Redis 큐 비동기 폴링·대기 순번, `stdin`/실행시간, Supabase 정규화 DB | 🟢 **운영 및 고도화 중 (v2.0)** |
| **Phase 2** | **백엔드 실행 서버 & 인프라 (Backend)** | **[Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)** | **Redis FIFO Queue + 독립 Sandbox Worker**, 4개 언어 비루트 Docker 샌드박스, JWT 검증, EC2 자원 다이어트(91MB), 깡통 서버 & **멀티 프로젝트 Nginx 라우팅 가이드** | 🟢 **운영 및 고도화 완료 (v2.0)** |
| **Phase 3** | **코딩 검증 프로세스 설계 (Judge Docs)** | **[Solvexa-HQ/code-judge-engine](https://github.com/Solvexa-HQ/code-judge-engine)** | Stage 1(기초 출력 비교) → Stage 2(테스트 하네스 검증) → Stage 3(Redis 비동기 채점 큐 기반 구축 완료) 아키텍처, 6대 판정 코드 기준 및 제출 DB 확장 설계 문서 | 🟢 **Stage 1·3 기반 적용 완료** |

---

## 💻 Phase 1: Cloud Web IDE & 문제 풀이 (`Solvexa-HQ/cloud-web-ide`)

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-web-ide](https://github.com/Solvexa-HQ/cloud-web-ide)**
- **핵심 구현 사항**:
  - **프로그래머스 스타일 3분할 UI & 모바일 대응**: 데스크톱 드래그 리사이즈 3분할 + 모바일 왼쪽 상단 `문제` 확장 토글 드로어, 코딩테스트 문제 20종(Lv.1~Lv.3) 제공
  - **원클릭 예제 채점 & 풀이 완료(✅) 기록**: 문제별 기댓값과 출력값을 1:1 정규화 비교하여 `PASS/FAIL` 리포트를 표시하고, 통과 시 해결률(`N / 20`) 및 완료 배지(로컬 + Supabase `solved_problems`) 기록
  - **표준 입력(`stdin`) & 실행 메타데이터**: `[실행 결과]` / `[입력값 (stdin)]` 탭 전환, 종료 상태 배지 및 실행 시간(`ms`) 표시
  - **정규화 DB & 자동 배포**: Supabase 5대 테이블 정규화 + RLS, GitHub Actions AWS S3 자동 배포 및 24시간 Keep-Alive 스케줄러

---

## 🛡️ Phase 2: 백엔드 실행 서버 & 인프라 관리 (`Solvexa-HQ/cloud-ide-backend`)

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/cloud-ide-backend](https://github.com/Solvexa-HQ/cloud-ide-backend)**
- **핵심 구현 사항**:
  - **4개 언어 격리 샌드박스**: Python 3.11, Java 17, C++ (GCC), Kotlin 1.9 비루트(`65534:65534`) + `read_only` + `cap_drop ALL` + `network_disabled` 격리 실행 및 `stdin` 파이핑
  - **백엔드 보안 하드닝**: Supabase JWT 서버 측 검증(`401`), 분당 15회 Rate Limit(`429`), 환경변수(`CODE_B64`, `STDIN_B64`) 기반 Command Injection 원천 차단
  - **인프라 구축 가이드 (`docs/`)**: [깡통 Ubuntu 서버 A-to-Z 구축 가이드](https://github.com/Solvexa-HQ/cloud-ide-backend/blob/main/docs/SERVER_SETUP_GUIDE.md) 및 운영/트러블슈팅 문서 완비

---

## ⚖️ Phase 3: 코딩 검증 프로세스 설계 (`Solvexa-HQ/code-judge-engine`)

- **레포지토리 바로가기**: **[https://github.com/Solvexa-HQ/code-judge-engine](https://github.com/Solvexa-HQ/code-judge-engine)**
- **핵심 설계 문서 (`docs/`)**:
  - [1. 채점 프로세스 진화 아키텍처 (Stage 1 기초 출력 대조 → Stage 2 테스트 하네스 → Stage 3 비동기 채점 큐)](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/EVALUATION_ARCHITECTURE.md)
  - [2. 채점 판정 기준(AC/WA/TLE/MLE/RE/CE) 및 안티-치팅 정책](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/VERDICT_CRITERIA.md)
  - [3. 채점·제출 이력 데이터베이스 확장 ERD 설계안](https://github.com/Solvexa-HQ/code-judge-engine/blob/main/docs/SUBMISSION_DB_DESIGN.md)
