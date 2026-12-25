# SF_SFaaS: 라인 가동 현황 실시간 모니터링 (FLOW)

현대오토에버 모빌리티 SW스쿨 스마트팩토리 과정 SFaaS 팀 프로젝트(1팀 가동가동해, 2026.11)를 한 레포에 모은 것입니다.
가상 설비 데이터를 쓴 교육 프로젝트이며 실제 공장에 적용한 것이 아닙니다.

## 구성
| 폴더 | 내용 | 원본 |
|---|---|---|
| `back-end/` | Spring Boot, PostgreSQL: REST, WebSocket, 판정 | [Back-End](https://github.com/GadongGadonghae/Back-End) |
| `front-end/` | Vue, Three.js: 3D 대시보드와 화면 | [Front-end](https://github.com/GadongGadonghae/Front-end) |
| `iot-pipeline/` | 가상 설비, MQTT, Node-RED, DB SQL | [IoT-Pipeline](https://github.com/GadongGadonghae/IoT-Pipeline) |

커밋 기록과 작성자는 원본을 그대로 가져왔습니다(폴더 경로를 붙이며 커밋 해시는 바뀜). Pull Request 기록은 원본 레포에 있습니다.

## 팀과 담당
| 이름 | 담당 (결과 보고서 기준) |
|---|---|
| 정연창 (팀장) | 프로젝트 관리, DB 및 IoT |
| 김유석 | PLC 데이터 수집, AI 보고서 개발, UI 수정 |
| 윤은빈 | 백엔드 API 명세 및 개발, 결과 보고서 작성 |
| 최나연 | 백엔드 API 명세 및 개발, 프론트엔드(3D) 개발 |
| 홍인기 | UI 기획, 프론트엔드 개발 |

코드 작성에는 AI 코딩 도구(Claude)를 사용했습니다.
