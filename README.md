# FLOW: 라인 가동 현황 실시간 모니터링 (SF_SFaaS)

차체 부품 생산라인의 가동 상태를 3D 화면으로 보여 주고, 이상 감지부터 원인 기록, 이슈 보고서 작성까지 한 흐름으로 잇는 웹 시스템입니다.

- 과정: 현대오토에버 모빌리티 SW스쿨 스마트팩토리 과정 SFaaS 팀 프로젝트
- 기간: 2026.11 (약 2주)
- 팀: 1팀 "가동가동해" 5명
- 범위: 1개 공장, 6개 라인(A~F), 설비 39대 (슬리팅 6, 프레스 24, 용접 6, 도장 2, 비전 검사 1)

> 교육용 프로젝트입니다. 설비 38대는 KAMP 공개 데이터를 재생한 가상 설비이고, PLC를 연동한 실설비는 1대입니다. 실제 공장에 적용하지 않았습니다.

## 내가 맡은 부분 (최나연)

백엔드 API 명세·개발과 프론트엔드(3D) 개발을 맡았습니다.

**백엔드**
- API 명세서 작성 및 버전 관리 (v3.1까지)
- 모니터링, 가동률, 계획, 제품 추적 API를 PostgreSQL에 연결
- 설비 상태 판정: 고장 > 통신 끊김 > 계획정지 > 대기 > 가동 순의 우선순위
- WebSocket(STOMP) 실시간 푸시 채널
- 제품 이동 기록(`product_flow`) 기반의 재공, 처리 중, 사이클 타임 계산
- 팀원이 만든 JWT 로그인을 개발 브랜치에 맞춰 옮기고 인증 실패 응답을 수정

**프론트엔드**
- 대시보드 3D 공장 보기 1차 구현 (상태 색, 3D·탑뷰 전환, 고장 팝업, 라인 흐름 강조)
- 라인 상세 화면 구성
- 계정별 권한, 보고서 결재 흐름, 임시 MES 화면 (브라우저 저장 기반의 시연용)
- 실서버 API 연결

### 해결한 문제
| 문제 | 원인 | 해결 |
|---|---|---|
| 평균 사이클 타임이 설정값과 다름 | 프레스 기록 시각이 단을 지날 때마다 덮였고, 평균이 긴 정지 간격에 끌려감 | 간격의 중앙값으로 바꾸고 프레스는 마지막 단만 계산 |
| 재공이 시작하자마자 1로 표시 | 처리 중인 제품이 재공에 포함됨 | 임시 보정을 버리고 제품 이동 기록 테이블 기준으로 계산 |
| 계획정지 상태가 테스트에서 안 잡힘 | 시각을 초 단위로 잘라 같은 초의 기록이 "시작 전"으로 판정 | 시각 처리 수정 |

자세한 기록: [back-end/docs/worklog.md](back-end/docs/worklog.md)

## 시스템 구조

```
가상 설비(player) · PLC
        │ MQTT (Mosquitto)
        ▼
Node-RED (수집·정제)
        ▼
PostgreSQL
        ▼
Spring Boot (판정 · REST · WebSocket · AI 보고서)
        ▼
Vue (3D 대시보드 · 가동률 · 알람 · 보고서 결재)
```

## 기술 스택
| 구분 | 기술 |
|---|---|
| 프론트엔드 | Vue 3, TypeScript, Vite, Three.js |
| 백엔드 | Java 17, Spring Boot, Spring Security + JWT, JPA |
| 데이터 | PostgreSQL, Node-RED, MQTT(Mosquitto), Python |
| AI | Gemini (보고서 문장 작성) |
| 협업 | GitHub, Jira, Swagger, Notion |

## 폴더 구성
| 폴더 | 내용 | 원본 레포 |
|---|---|---|
| [back-end/](back-end) | 서버, API, 판정 | [Back-End](https://github.com/GadongGadonghae/Back-End) |
| [front-end/](front-end) | 화면 | [Front-end](https://github.com/GadongGadonghae/Front-end) |
| [iot-pipeline/](iot-pipeline) | 가상 설비, 수집 흐름, DB SQL | [IoT-Pipeline](https://github.com/GadongGadonghae/IoT-Pipeline) |

## 실행
**화면만 보기 (데모 데이터, 백엔드 불필요)**
```bash
cd front-end
npm install
npm run dev   # http://localhost:5173
```

**전체 실행**: [iot-pipeline/README.md](iot-pipeline/README.md)를 따라 합니다. 원본 문서의 `IoT-Pipeline`, `Back-End`, `Front-end` 폴더는 이 레포의 `iot-pipeline`, `back-end`, `front-end`입니다.

## 팀
| 이름 | 담당 |
|---|---|
| 정연창 (팀장) | 프로젝트 관리, DB 및 IoT |
| 김유석 | PLC 데이터 수집, AI 보고서 개발, UI 수정 |
| 윤은빈 | 백엔드 API 명세 및 개발, 결과 보고서 작성 |
| 최나연 | 백엔드 API 명세 및 개발, 프론트엔드(3D) 개발 |
| 홍인기 | UI 기획, 프론트엔드 개발 |

## 참고
- 코드와 문서 작성에 AI 코딩 도구(Claude)를 사용했습니다.
- 팀의 세 레포를 커밋 기록과 작성자를 유지한 채 합쳤습니다 (커밋 해시는 바뀜). Pull Request 기록은 원본 레포에 있습니다.
