# game_skills

Claude Code로 게임을 만들 때 쓰는 스킬 모음입니다.

## 설치 (새 컴퓨터)

`.claude\skills` 폴더가 없거나 비어 있을 때:

```powershell
git clone https://github.com/rusharp1/game_skills.git "$env:USERPROFILE\.claude\skills"
```

최신 상태로 맞출 때:

```powershell
git -C "$env:USERPROFILE\.claude\skills" pull
```

## 역할 스킬 (직접 작성)

각 세션에서 명령 한 줄로 부른다. 경로를 생략하면 현재 폴더를 쓴다.

| 명령 | 역할 | 쓰는 스킬 |
|---|---|---|
| `/role-lead 경로` | 총괄: 목표, 작업 분배, 유지·폐기 결정 | prototype-fast |
| `/role-ui-design 경로` | UI 설계서 작성 | game-ui-ux, game-ui-design |
| `/role-ui-build 경로` | UI 구현 | godot-ui-control |
| `/role-code 경로` | 게임 로직, 씬, 시그널 | godot-gdscript, godot-nodes-scenes |
| `/role-qa 경로` | 테스트 계획, 자동 테스트, 결과 기록 | godot-gdscript-headless-testing |
| `/role-build 경로` | 안드로이드 빌드 | godot-export |

순서: 총괄 → UI 설계 → (코드·씬, UI 구현) → QA → 빌드.
게임 정보는 각 프로젝트의 `docs/brief.md`에 있고, 게임 사이에 배운 점은 `role-lead/lessons.md`에 쌓인다.

## 외부 스킬 (오픈소스, Apache-2.0)

각 폴더에 원본 LICENSE를 함께 넣었다.

| 스킬 | 출처 |
|---|---|
| game-ui-ux, godot-gdscript, godot-nodes-scenes, godot-ui-control, godot-gdscript-headless-testing, godot-export, prototype-fast | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) |
| game-ui-design | [omer-metin/skills-for-antigravity](https://github.com/omer-metin/skills-for-antigravity) |
