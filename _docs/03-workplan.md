# 실검증 작업계획

| 담당 | 범위 | 경로 | 의존성 및 검증 |
| --- | --- | --- | --- |
| 메인 세션 | 기준선 복원 | 저장소 전체 | GitHub `main`의 `a18be99`로 고정하고 Git 객체 및 매니페스트 확인. 109개 테스트 및 로컬 스모크 실행. |
| 메인 세션 | 원문ㆍ자격 증명 결함 재현과 수정 | `runtime/anda/engine.py`, `runtime/anda/relay.py`, `scripts/verify_live.py`, `tests/test_relay.py` | 원장과 실제 MCP 프로세스, 합성 REST 응답으로 실패와 수정 결과를 확인. |
| 메인 세션 | 설치본과 작업 기록 검증 | `SKILL.md`, `MANIFEST.json`, `references/live-acceptance.ko.md`, `references/handoff.ko.md`, `VERIFICATION-RELAY.md` | 새 패키지와 상태 경로의 실제 로컬 CLI/MCP 검증. 승인된 비공개 대상 및 자격 증명이 있는 경우에만 외부 검증 가능. |

기준 복원, 회귀 재현·수정과 설치본 로컬 검증을 완료했다. 작업 결과를 로컬 `main`에 통합하고 검증용 임시 설치본, 상태와 캐시를 정리했다. 외부 왕복 및 네이티브 Codex 훅 실검증은 미검증으로 남겼다. 실행 결과, Git 확인 명령과 재개 절차는 [검증 기록](../VERIFICATION-RELAY.md)과 [인수인계](../references/handoff.ko.md)에 있다.
