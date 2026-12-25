# Game Design Skills

[English](README.md)

게임 아이디어를 구체화하고, 연결된 기획 문서를 만들고, 기능 스펙을 플레이 가능한 변경으로 이어주는 에이전트 스킬 세 개.

| 원하는 결과 | 사용할 스킬 | 산출물 |
| --- | --- | --- |
| “지금 나갈지 조금 더 버틸지 고민하는 게임을 구상해줘.” | [게임 구상](skills/game-ideation/SKILL.md) | 한 페이지 구상안과 첫 플레이 실험 |
| “기체별 장착 규칙을 기능 스펙에 반영해줘.” | [기획서 제작](skills/game-design-docs/SKILL.md) | 총괄 기획서, 기준 규칙, 기능 스펙, 구현 PRD |
| “기체별 장착 제한을 격납고에서 작동하게 해줘.” | [기능 구현](skills/game-feature-workflow/SKILL.md) | 실제 진입점의 변경과 검증 결과 |

```mermaid
flowchart LR
    A["원하는 재미 또는 소재"] --> B["한 페이지 구상안"]
    B --> C["기획서와 구현 PRD"]
    F["기존 기획 변경"] --> C
    C --> D["구현과 검증"]
    B -. "작은 실험" .-> D
    E["기존 레포의 기능 요청"] --> D
```

사용자가 구상안, 문서 수정, 실제 구현 중 무엇을 원하는지 보고 시작점을 고른다. 기획과 구현을 함께 요청하면 기준 규칙과 관련 스펙을 먼저 갱신한다. 기능을 바꿀 때는 원하는 플레이 변화만 설명하면 된다.

## 프로젝트에서 사용하기

```sh
npx skills add dogstar-skills/game-design-skills
```

1. GitHub에서 **Code → Download ZIP**을 선택하고 압축을 푼다.
2. `skills/`에서 필요한 스킬 폴더를 통째로 복사한다. 게임 프로젝트의 Claude Code 폴더는 `.claude/skills/`, Codex 폴더는 `.agents/skills/`다. `SKILL.md`와 같은 폴더의 참고자료를 함께 둔다.
3. 게임 프로젝트를 열고 스킬 이름을 선택하거나 요청에 넣는다. 자연어로 요청할 때는 에이전트가 스킬 설명을 보고 선택할 수도 있다. [Claude Code 안내](https://code.claude.com/docs/en/skills) · [Codex 안내](https://developers.openai.com/codex/skills)

### 프로젝트 지침

Codex는 `AGENTS.md`에, Claude Code는 `CLAUDE.md`에 아래 규칙을 추가한다.

```md
게임 개발 요청을 받으면 아래에서 해당하는 스킬을 읽고, 사용할 스킬 이름을 먼저 밝힌다.
- 아이디어, 핵심 루프, 플레이 실험은 game-ideation을 따른다.
- 규칙, 밸런스 설계, 기능 명세, PRD는 game-design-docs를 따른다.
- 프로토타입 제작, 기능 구현, 버그 수정, 검증은 game-feature-workflow를 따른다.
기획과 구현을 함께 요청하면 game-design-docs를 먼저 적용한 뒤 game-feature-workflow를 따른다.
설명이나 검증만 요청하면 파일을 수정하지 않는다.
```

## 예시

[잔류 방어선](examples/residual-defense.md)에서 드론 장착 규칙 하나가 구상, 기획, 구현 검증으로 이어지는 과정을 볼 수 있다.
