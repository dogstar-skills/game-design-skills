# Game Design Skills

[English](README.md)

아이디어 구상부터 플레이 가능한 빌드까지 지원하는 스킬 다섯 개다. 원하는 결과에 맞춰 필요한 단계부터 시작한다.

| 원하는 결과 | 사용할 스킬 | 산출물 |
| --- | --- | --- |
| “지금 나갈지 조금 더 버틸지 고민하는 게임을 구상해줘.” | [게임 구상](skills/game-ideation/SKILL.md) | 한 페이지 구상안과 첫 플레이 실험 |
| “기체별 장착 규칙을 기능 스펙에 반영해줘.” | [기획서 제작](skills/game-design-docs/SKILL.md) | 총괄 기획서, 기준 규칙, 기능 스펙, 구현 PRD |
| “기체별 장착 제한을 격납고에서 작동하게 해줘.” | [기능 구현](skills/game-feature-workflow/SKILL.md) | 실제 진입점의 변경과 검증 결과 |
| “여러 기능을 통합하고 출시 후보 빌드를 검증해줘.” | [게임 제작](skills/game-production/SKILL.md) | 플레이 가능한 빌드와 검증 결과, 남은 위험 |
| “에셋을 만들어 게임에 적용하고 검수해줘.” | [에셋 제작](skills/game-asset-production/SKILL.md) | 편집용 원본과 게임용 파일, 적용 결과 |

```mermaid
flowchart LR
    A["원하는 재미 또는 소재"] --> B["한 페이지 구상안"]
    B --> C["기획서와 구현 PRD"]
    F["기존 기획 변경"] --> C
    C --> D["기능 구현과 검증"]
    C --> G["에셋 제작"]
    D --> H["빌드 통합과 테스트"]
    G --> H
    B -. "작은 실험" .-> D
    E["기존 레포의 기능 요청"] --> D
```

코드와 에셋을 각각 만들 때부터 빌드에서 함께 확인할 때까지 같은 기능 ID와 합격 기준을 사용한다.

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
게임 개발 요청을 받으면 아래에서 해당하는 스킬을 읽고, 사용할 스킬 이름을 먼저 밝힌다. 연결된 참고 문서는 작업에 필요한 것만 읽는다.
- 아이디어, 핵심 루프, 실험 설계와 결과 해석은 game-ideation을 따른다.
- 규칙, 수치 검증과 밸런스, 기능 명세, 에셋 범위, PRD는 game-design-docs를 따른다.
- 단일 기능 구현, 실험용 프로토타입, 디버깅, 성능 측정, 회귀 검사는 game-feature-workflow를 따른다.
- 구조 설계, 통합, 진행 진단, 다음 작업, 빌드와 출시 판단, 패치는 game-production을 따른다.
- 아트 디렉션과 에셋 제작, 변환, 적용, 검수는 game-asset-production을 따른다.
확정한 명세는 재사용한다. 기획 변경과 구현을 함께 요청하면 game-design-docs로 기준 규칙을 먼저 갱신한다.
설명이나 검증만 요청하면 파일을 수정하지 않는다.
```

## 예시

[잔류 방어선](examples/residual-defense.md)에서 드론 장착 규칙 하나가 구상, 기획, 구현 검증으로 이어지는 과정을 볼 수 있다.
