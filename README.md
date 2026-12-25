# Game Design Skills

[한국어](README.ko.md)

Three agent skills for exploring a game idea, writing linked design documents, and turning a feature spec into a playable change. Use one skill for a focused request or carry the same decision from concept to implementation.

| If you want to… | Use | What you get |
| --- | --- | --- |
| Explore the tension of “leave now or stay for one more reward” | [Game Ideation](skills/game-ideation/SKILL.md) | A one-page concept and the smallest experiment worth playing |
| Document a rule or revise an existing feature | [Game Design Docs](skills/game-design-docs/SKILL.md) | A linked design index, owning rules, player-facing specs, and implementation requirements |
| Make the feature playable or check how it behaves | [Game Feature Workflow](skills/game-feature-workflow/SKILL.md) | A scoped implementation or verification result grounded in the repository's specs |

## How the skills fit together

```mermaid
flowchart LR
    Idea["Feeling or game idea"] --> Concept["One-page concept"]
    Concept --> Docs["Design docs and PRD"]
    Change["Existing design change"] --> Docs
    Docs --> Play["Implementation and verification"]
    Concept -. "Small experiment" .-> Play
    Existing["Existing project and feature request"] --> Play
```

The user's requested outcome determines where work starts. “Document which drone frames accept a turret module” starts in design. “Make those restrictions work in the hangar” starts in implementation. If the request asks for both, update the owning rule and its spec before implementing it. Feature requests can be phrased in player language. The agent follows the links to the matching requirement.

## Use in a project

1. On GitHub, open **Code → Download ZIP** and extract the archive.
2. From `skills/`, copy the whole folder for each skill you want into the appropriate folder in the **game project**. Keep its supporting files beside `SKILL.md`.

   | Agent | Project folder |
   | --- | --- |
   | Claude Code | `.claude/skills/` |
   | Codex | `.agents/skills/` |

3. Open your game project in the agent. Select the skill by name if the agent offers a skill picker, or include the name and the task in your message. The skill descriptions also help the agent select a skill from a natural-language request.

For platform details, see the [Claude Code skill guide](https://code.claude.com/docs/en/skills) and the [Codex skill guide](https://developers.openai.com/codex/skills).

## Worked example

[Residual Defense](examples/residual-defense.md) shows how one drone loadout rule moves from a player choice to a documented rule and a playable check.

Each skill folder includes its own templates or references. A game project can use the skill alongside its existing document locations, rules, and test tools.

## Install with PowerShell

Run from the game project root with Git installed. For Claude Code set `$dest` to `.claude/skills`. The script checks for existing skill folders before copying. The clone remains in the temporary directory at `$src`.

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

Use the [behavior checks](evals/scenarios.md) to test explanations, edits, implementation and verification separately.
