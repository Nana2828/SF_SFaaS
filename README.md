# FLOW: 라인 가동 현황 모니터링 시스템

차체 부품 생산라인의 설비 상태를 실시간으로 3D 화면에 보여 주고, 고장이 나면 원인 기록과 AI 보고서, 결재까지 한 흐름으로 잇는 시스템.

## 한눈에 보기

```mermaid
flowchart LR
    A[🏭 1. 설비 신호<br/>가상 설비 38대 · PLC 1대] --> B[📡 2. 수집<br/>MQTT · Node-RED가 DB에 저장]
    B --> C[⚙️ 3. 판정<br/>서버가 OK/NG · 설비 상태 판단]
    C --> D[🖥️ 4. 모니터링<br/>3D 배치도 · 가동률 · 알람]
    D --> E[📝 5. 대응<br/>AI 보고서 → 결재 → MES 전송]
```

- **라인 담당자**는 설비 이상을 확인하고 조치 내용을 남긴다.
- **생산관리 팀장**은 가동률과 실적을 확인하고 AI 보고서를 작성한다.
- **공장장**은 보고서를 결재하고 생산 목표와 사용자를 관리한다.
- 처음 본다면 위 흐름과 아래 "시스템 구성도"만 읽어도 전체 그림이 잡힌다.

### 왜 만들었나

| 지금 (시나리오 설정) | 목표 |
|---|---|
| 설비 상태를 현장에 가서 직접 확인 | 3D 배치도에서 전체 설비 상태와 물류 흐름을 실시간 확인 |
| 정지 원인 파악에 시간이 걸림 | 비가동 원인을 자동으로 구분해 알람 이력에 기록 |
| 생산 실적을 한눈에 보기 어려움 | 목표 대비 실적·가동률 확인, AI 이슈 보고서 작성 |

### 시연: 설비가 고장 나면

C라인 프레스 3호기가 고장 나면 알림이 뜨고, 배치도에 해당 설비가 빨간색으로 표시된다.

![고장 알림 팝업과 3D 배치도의 고장 설비](docs/images/fault-alert.png)

부족 수량 194개를 다른 라인에 배정하는 보고서를 공장장이 결재하면, 쉬고 있던 E라인이 가동한다.

![결재 후 E라인에 194개가 배정된 화면](docs/images/plan-applied.png)

시연 영상: [생산량 증가 요청](https://drive.google.com/file/d/1oh6N__0dpCklfy40rsRdl2PO-BuUdiWW/view?usp=sharing) · [설비 고장](https://drive.google.com/file/d/1oiMDvnB5bMEs5hCUPTrCh_LpixBTVfoP/view?usp=sharing)

## 프로젝트 정보와 내 담당

> 수집된 설비 데이터를 **판정하고 계산해 화면에 넘기는 백엔드**와 **3D 공장 화면을 포함한 프론트 일부**를 맡았습니다. 5명이 만든 교육용 프로젝트입니다.

| 항목 | 내용 |
|---|---|
| 과정 | 현대오토에버 모빌리티 SW 스쿨 스마트팩토리 과정 |
| 시기 | 2026.11 |
| 팀 | 5명 |
| 성격 | 교육용 시나리오 프로젝트. 설비 38대는 KAMP 데이터를 재생한 가상 설비이며, 실제 공장에 적용한 것이 아닙니다 |
| 팀 결과 | 1개 공장, 6개 라인, 설비 39대 모니터링. 고장 알림 → 계획 수정 보고서 → 결재 → 라인 재배정 시연 |

### 팀 구성

| 역할 | 맡은 부분 |
|---|---|
| **나 (이 저장소 소유자)** | **백엔드 API 명세·개발, 설비 상태 판정, 3D 공장 화면** |
| 팀장 | 프로젝트 관리, DB, IoT 수집 |
| 팀원 A | PLC 데이터 수집, AI 보고서, UI 수정 |
| 팀원 B | 로그인·사용자 API, 결과 보고서 |
| 팀원 C | UI 기획, 프론트엔드 |

### 내가 만든 부분

![3D 공장 배치도: 라인별 설비 상태와 고장 설비 표시 (팀 최종 화면, 결과 보고서)](docs/images/factory-3d.png)

1. **API 명세와 구현**: 명세서를 작성·관리하고 모니터링, 가동률, 계획, 제품 추적 API를 PostgreSQL에 연결했습니다.
2. **설비 상태 판정**: 고장 > 통신 끊김 > 계획정지 > 대기 > 가동 순서로 상태를 정하고, 측정값이 기준치를 벗어나면 제품을 NG로 판정합니다.
3. **실시간 전달**: 판정 결과를 WebSocket(STOMP)으로 화면에 보냅니다.
4. **3D 공장 화면**: 설비 상태 색, 3D·탑뷰 전환, 고장 팝업, 라인 흐름 강조를 처음 구현했습니다. 이후 팀원들이 함께 고도화했습니다.
5. **화면 흐름**: 라인 상세 화면, 계정별 권한과 결재 흐름, 임시 MES(브라우저 저장 기반 시연용)를 만들었습니다.

![라인 상세 화면: 실적·OEE, 공정별 설비 상태, 알람 이력 (팀 최종 화면)](docs/images/line-detail.png)

### 대표 문제 해결: 재공이 시작하자마자 1로 보이는 오류

- **문제**: 시뮬레이션을 시작하자마자 슬리팅과 프레스 사이 재공이 라인마다 1개로 표시됐습니다.
- **원인 파악**: 프레스 데이터가 첫 단을 끝낼 때 생겨서, 아직 처리 중인 제품이 재공으로 세졌습니다.
- **해결**: 라인마다 1개를 빼는 임시 보정은 한 라인의 값이 갑자기 4에서 1로 떨어지는 증상이 남아 버렸습니다. 단별 시각이 필요하다고 DB 담당에게 요청했고, DB 담당이 확정한 이동 기록 테이블(`product_flow`, 설비에 들어가고 나간 시각)을 반영해 재공과 처리 중을 나눠 계산했습니다.
- **결과**: 재공, 처리 중, 대기, 사이클 타임을 같은 이동 기록에서 계산하게 됐습니다. 별도의 정확도 측정은 하지 않았습니다.

다른 문제와 해결 과정은 [back-end/docs/worklog.md](back-end/docs/worklog.md)에 정리했습니다.

### 개발 방식과 한계

- 코드는 Claude(AI)와 함께 작성했습니다. 판정 기준 결정, DB 담당 요청, 증상 확인은 직접 했습니다([작업 기록](back-end/docs/worklog.md)).
- 가상 설비 중심의 시나리오 검증이며, 실제 설비 제어는 하지 않습니다. MES는 임시 화면입니다.
- 응답 시간이나 처리량 같은 성능은 측정하지 않았습니다.
- 재공 계산은 이동 기록 전체를 매번 읽으므로, 데이터가 많이 쌓이면 집계 방식을 바꿔야 합니다.

<details>
<summary>내가 작성한 코드 위치</summary>

| 내용 | 위치 |
|---|---|
| 판정 | `back-end/src/main/java/com/gadong/sfaas/judge/` |
| 모니터링·제품 추적 API | `back-end/src/main/java/com/gadong/sfaas/monitoring/` |
| 가동률·계획 API | `back-end/src/main/java/com/gadong/sfaas/availability/` |
| 실시간 푸시 (첫 구현) | `back-end/src/main/java/com/gadong/sfaas/push/` |
| 3D 공장 (첫 구현) | `front-end/src/components/domain/factory3d/` |
| API 명세 | [back-end/docs/api-spec.md](back-end/docs/api-spec.md) |

위 폴더에는 팀원이 이후에 추가·수정한 코드도 있습니다. AI 보고서(`report/`), 슬랙 알림(`notify/`), 수집 파이프라인(`iot-pipeline/`)은 제 담당이 아닙니다.

</details>

**목차**
1. [시스템 구성도](#1-시스템-구성도)
2. [데이터 흐름](#2-데이터-흐름)
3. [저장소 구조](#3-저장소-구조)
4. [모듈별 정보](#4-모듈별-정보)
5. [DB 주요 테이블](#5-db-주요-테이블)
6. [사용자 인증과 권한](#6-사용자-인증과-권한)
7. [실행 방법](#7-실행-방법)

## 1. 시스템 구성도

```mermaid
flowchart LR
    subgraph EQ[설비]
        SIM[player.py<br/>가상 설비]
        PLC[PLC · 인버터]
    end

    subgraph COL[수집]
        MQ[Mosquitto<br/>MQTT]
        NR[Node-RED<br/>정제·저장]
    end

    subgraph SRV[서버]
        BE[Spring Boot<br/>판정 · REST · WebSocket]
        DB[(PostgreSQL)]
    end

    FE[Vue<br/>3D 대시보드]
    LLM[Gemini API]

    SIM --> MQ
    PLC --> MQ
    MQ --> NR
    NR --> DB
    BE <--> DB
    FE -->|REST| BE
    BE -->|WebSocket| FE
    BE -->|계산 결과| LLM
```

**원칙**
- 판정은 백엔드 한 곳에서만 한다. Node-RED는 값을 정제해 저장만 한다.
- AI 보고서의 수치와 라인 배정은 서버 코드가 계산하고, LLM은 문장만 작성한다.
- 판정을 하는 백엔드는 한 대만 켠다. 여러 대가 같은 DB에 판정을 쓰면 결과가 겹친다.

## 2. 데이터 흐름

```mermaid
sequenceDiagram
    participant EQ as 설비
    participant NR as Node-RED
    participant DB as PostgreSQL
    participant BE as 백엔드
    participant FE as 화면
    actor 팀장 as 생산관리 팀장
    actor 장 as 공장장

    EQ->>NR: 측정값·상태 신호 (MQTT)
    NR->>DB: 저장
    loop 1초마다
        BE->>DB: 판정 대상 조회
        BE->>DB: OK/NG · 설비 상태 저장
        BE-->>FE: 실시간 푸시
    end
    팀장->>FE: 고장 건으로 보고서 요청
    FE->>BE: AI 보고서 생성
    BE->>BE: 부족 수량·배정 계산 후 LLM 호출
    BE-->>FE: 보고서
    장->>FE: 결재
    FE->>BE: 수정 계획 반영
```

## 3. 저장소 구조

```
SF_SFaaS/
├── README.md
├── docs/images/       README용 이미지
├── back-end/          Java · Spring Boot
│   ├── docs/          API 명세, 판정 설계, 작업 기록
│   └── src/
├── front-end/         Vue · TypeScript
│   ├── docs/
│   └── src/
└── iot-pipeline/      Python · Node-RED · SQL
    ├── player/        가상 설비
    ├── nodered/       수집 흐름
    └── schema.sql     DB 구조
```

팀의 세 레포([Back-End](https://github.com/GadongGadonghae/Back-End), [Front-end](https://github.com/GadongGadonghae/Front-end), [IoT-Pipeline](https://github.com/GadongGadonghae/IoT-Pipeline))를 커밋 기록과 작성자를 유지한 채 합쳤습니다. Pull Request 기록은 원본 레포에 있습니다.

## 4. 모듈별 정보

| 모듈 | 폴더 | 기술 | 포트 | 담당 |
|---|---|---|---|---|
| 화면 | `front-end` | Vue 3, TypeScript, Three.js | 5173 | 팀원 C, 나 외 |
| 서버 | `back-end` | Java 17, Spring Boot, JWT | 8080 | 나, 팀원 A·B, 팀장 |
| 수집 흐름 | `iot-pipeline/nodered` | Node-RED | 1880 | 팀장 외 |
| 브로커 | | Mosquitto (MQTT) | 1883 | 팀장 외 |
| 가상 설비 | `iot-pipeline/player` | Python | | 팀장 외 |
| DB | `iot-pipeline/schema.sql` | PostgreSQL | 5432 | 팀장 |

## 5. DB 주요 테이블

![ERD: 25개 테이블 (결과 보고서)](docs/images/erd.png)

핵심 관계만 줄이면 아래와 같다.

```mermaid
erDiagram
    line |o--o{ equipment : "라인 설비"
    process ||--o{ equipment : "공정"
    line ||--o{ production_target : "일별 목표"
    equipment ||--o{ threshold : "관리 기준"
    equipment ||--o{ product_flow : "제품 이동 기록"
    equipment ||--o{ equipment_status_history : "상태 이력"
    equipment ||--o{ downtime_event : "비가동"
    equipment ||--o{ alarm : "알람"
    downtime_code ||--o{ downtime_event : "원인 코드"
    reassignment_report ||--o{ reassignment_detail : "재배정 내역"
```

- 공정별 측정값은 `slitting_data`, `press_data`, `welding_data`, `painting_data`, `inspection_result`에 저장한다.
- 도장·검사 같은 공용 설비는 라인이 비어 있다.
- 전체 구조는 [iot-pipeline/schema.sql](iot-pipeline/schema.sql) 참고.

## 6. 사용자 인증과 권한

로그인하면 JWT를 발급하고(유효 7일), 역할에 따라 기능을 구분한다.

| 기능 | 공장장 | 생산관리 팀장 | 라인 담당자 | 캠퍼스장 |
|---|---|---|---|---|
| 조회 | O | O | O | O |
| 알람 조치 작성 | | O | O | |
| 생산 목표 설정 | O | | | |
| 관리 기준 설정 | | O | | |
| 사용자 관리 | O | | | |
| AI 보고서 작성 | | O | | |
| AI 보고서 결재 | O | | | |

## 7. 실행 방법

### 화면만 보기 (데모 데이터)

Node.js 22가 필요하다. 백엔드와 DB 없이 뜬다.

```powershell
cd front-end
npm install
npm run dev
```

`http://localhost:5173`에 접속한다.

### 전체 실행

PostgreSQL 17, Mosquitto, Node-RED, Java 17, Python이 필요하다. 설치와 실행 순서는 [iot-pipeline/README.md](iot-pipeline/README.md)를 따른다. 그 문서의 `IoT-Pipeline`, `Back-End`, `Front-end` 폴더는 이 레포의 `iot-pipeline`, `back-end`, `front-end`다.

켜는 순서: **Mosquitto → Node-RED → 백엔드 → 프론트 → 가상 설비 재생**
