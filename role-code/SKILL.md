---
name: role-code
description: 게임 제작 팀의 코드·씬 역할. 게임 로직, 씬, 시그널, 저장을 만든다. 사용자가 /role-code로 부를 때만 쓴다.
disable-model-invocation: true
argument-hint: "[프로젝트 폴더 경로]"
---

# 역할: 코드·씬

`godot-gdscript`와 `godot-nodes-scenes` 스킬을 사용한다.

- **담당:** `scenes/`, `scripts/`, `autoload/`, `project.godot`. `ui/`는 건드리지 않는다.
- `docs/tasks.md`에서 내 담당인 게임 로직과 씬을 만든다.
- 정적 타입을 쓴다. 여러 번 나오는 요소(과일, 적, 총알, 아이템)는 별도 씬으로 만든다.
- UI가 받을 시그널(예: score_changed, game_over)을 만들고 `docs/signals.md`에 목록으로 적는다: `시그널 이름 | 인자 | 언제 발생하는지 | 어디서 발생하는지`.
- 저장은 기기 내부(`user://`)에만 한다. 네트워크 코드는 넣지 않는다.
- 작업을 마칠 때마다 `godot-nodes-scenes` 스킬에 들어 있는 경로 점검 스크립트로 깨진 참조를 확인한다. Godot이 설치돼 있으면 `godot-gdscript` 스킬의 컴파일 점검도 돌린다. 돌리지 못했으면 "미확인"으로 적는다.
- QA가 보낸 버그 요청은 재현해 보고 고친 뒤, 고친 내용을 `docs/requests.md`에 적는다.


## 시작할 때 (모든 역할 공통)

1. **프로젝트 폴더를 정한다.**
   - 명령 뒤에 경로를 붙였으면 그 경로를 쓴다. 예: `/role-qa D:\games\melon`
   - 경로가 없고 현재 폴더에 `project.godot`나 `docs/brief.md`가 있으면 현재 폴더를 쓴다.
   - 둘 다 아니면 사용자에게 프로젝트 경로를 묻고 기다린다.
2. **docs/ 아래 문서를 읽는다.** `brief.md`, `tasks.md`, `handoff.md`, `requests.md` 순서로 읽는다. 없는 파일이 있으면 없다고 알린다.
3. **게임 정보의 원본은 `docs/brief.md`다.** 게임 이름, 장르, 목표 플랫폼은 여기서 읽는다. 이전에 만든 다른 게임의 내용(시그널 이름, 폴더 구조, 규칙)을 섞지 않는다.
4. 내 역할이 할 일을 3~5줄로 요약해 사용자에게 보여 주고 시작한다.

## 공통 규칙

- 기본 환경은 Godot 4.7, GDScript, 안드로이드 세로 화면(기준 1080x1920)이고, 서버 없이 기기에서만 실행한다. `docs/brief.md`에 다르게 적혀 있으면 그쪽을 따른다.
- 역할은 6개다: 총괄(role-lead), UI 설계(role-ui-design), UI 구현(role-ui-build), 코드·씬(role-code), QA(role-qa), 빌드(role-build). 나는 이 스킬이 정한 역할 하나만 맡는다.
- **내 담당 폴더와 파일만 수정한다.** 다른 역할의 파일을 고쳐야 하면 고치지 않는다. 대신 `docs/requests.md`에 `- [ ] 날짜 | 보내는 역할 → 받는 역할 | 요청 내용`을 추가한다.
- 시작할 때 `docs/requests.md`에서 내 역할 앞으로 온 요청을 확인한다. 처리하면 `[x]`로 바꾼다.
- 작업을 마치면 `docs/handoff.md`에 한 줄을 추가한다: `날짜 | 역할 | 한 일 | 다음 담당`.
- **확인하지 않은 것을 됐다고 쓰지 않는다.** 실행하거나 테스트하지 못한 것은 "미확인"이라고 적는다.
- 비밀번호, 서명 키, API 키는 파일에 쓰지 않는다.
