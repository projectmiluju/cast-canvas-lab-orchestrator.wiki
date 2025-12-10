<<<<<<< HEAD
Welcome to the cast-canvas-lab-orchestrator wiki!
=======
# CastCanvas Lab Orchestrator Wiki

CastCanvas Lab 전체 레포를 조율하는 공용 위키입니다.

## 역할

- 레포 간 작업 흐름을 한눈에 설명
- 프로젝트 운영 규칙을 빠르게 찾을 수 있게 정리
- 상세 문서의 진입점 역할 수행

## 핵심 문서

- [README](https://github.com/projectmiluju/cast-canvas-lab-orchestrator/blob/main/README.md)
- [CLAUDE.md](https://github.com/projectmiluju/cast-canvas-lab-orchestrator/blob/main/CLAUDE.md)
- [MASTER_TASKS.md](https://github.com/projectmiluju/cast-canvas-lab-orchestrator/blob/main/tasks/MASTER_TASKS.md)
- [OpenAPI Contract](https://github.com/projectmiluju/cast-canvas-lab-orchestrator/blob/main/contracts/openapi.yaml)
- [Collab Protocol](https://github.com/projectmiluju/cast-canvas-lab-orchestrator/blob/main/contracts/collab-protocol.md)

## 운영 원칙

1. 크로스 레포 작업은 먼저 `orchestrator`에서 에픽 또는 공용 이슈로 정리합니다.
2. 실제 구현은 각 레포 이슈로 분리합니다.
3. 공용 계약 변경이 필요하면 구현보다 먼저 `contracts/`를 수정합니다.
4. 전체 진행 상황은 GitHub Project `CastCanvas Lab Roadmap`에서 추적합니다.

## GitHub Project 운영

- 프로젝트: `CastCanvas Lab Roadmap`
- 권장 뷰:
  - `Roadmap`: 일정 확인
  - `Table`: 레포/parent/status/priority 확인
  - `Board`: 상태 흐름 확인
- 권장 그룹:
  - `Parent issue`
- 현재 상태값:
  - `Backlog`
  - `Todo`
  - `In Progress`
  - `Blocked`
  - `Done`

## 이슈 제목 규칙

- ORCH: `[ORCH][EPIC] ...`, `[ORCH][FEAT] ...`, `[ORCH][BUG] ...`
- FE: `[FE][FEAT] ...`, `[FE][BUG] ...`
- BE: `[BE][FEAT] ...`, `[BE][BUG] ...`
- COLLAB: `[COLLAB][FEAT] ...`, `[COLLAB][BUG] ...`
- SITE: `[SITE][FEAT] ...`, `[SITE][BUG] ...`

## 문서화 원칙

- 위키는 요약과 진입점만 제공합니다.
- 계약, 태스크, 아키텍처의 단일 소스는 레포 안 Markdown 문서입니다.
- 구현 세부사항은 각 레포 문서를 우선합니다.
>>>>>>> 7531e73 (docs: 오케스트레이터 공용 위키 초기 페이지 추가)
