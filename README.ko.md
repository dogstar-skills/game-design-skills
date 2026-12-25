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

1. GitHub에서 **Code → Download ZIP**을 선택하고 압축을 푼다.
2. `skills/`에서 필요한 스킬 폴더를 통째로 복사한다. 게임 프로젝트의 Claude Code 폴더는 `.claude/skills/`, Codex 폴더는 `.agents/skills/`다. `SKILL.md`와 같은 폴더의 참고자료를 함께 둔다.
3. 게임 프로젝트를 열고 스킬 이름을 선택하거나 요청에 넣는다. 자연어로 요청할 때는 에이전트가 스킬 설명을 보고 선택할 수도 있다. [Claude Code 안내](https://code.claude.com/docs/en/skills) · [Codex 안내](https://developers.openai.com/codex/skills)

## 예시

[잔류 방어선](examples/residual-defense.md)에서 드론 장착 규칙 하나가 구상, 기획, 구현 검증으로 이어지는 과정을 볼 수 있다.

## PowerShell에서 설치하기

Git이 설치된 환경에서 게임 프로젝트 루트에 아래 명령을 실행한다. 기본 대상은 Codex다. Claude Code는 `$dest`를 `.claude/skills`로 바꾼다. 같은 이름의 폴더가 있으면 복사 전에 멈춘다. 원본은 임시 폴더 `$src`에 남는다.

```powershell
$src = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
git clone --quiet https://github.com/dogstar-skills/game-design-skills.git $src
if ($LASTEXITCODE) { throw 'Clone failed' }
$dest = '.agents/skills'
$names = 'game-ideation','game-design-docs','game-feature-workflow'
foreach ($name in $names) {
    if (Test-Path -LiteralPath "$dest/$name") { throw "Already installed: $name" }
}
New-Item -ItemType Directory -Force -Path $dest | Out-Null
foreach ($name in $names) {
    Copy-Item -LiteralPath "$src/skills/$name" -Destination $dest -Recurse -ErrorAction Stop
}
```

[요청별 검증 사례](evals/scenarios.md)에서 설명, 문서 수정, 구현, 검증을 각각 시험할 수 있다.
