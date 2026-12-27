# Game Design Skills

[한국어](README.ko.md)

Five skills for taking a game from concept to a playable build. Start with the outcome you need.

| If you want to… | Use | What you get |
| --- | --- | --- |
| Explore the tension of “leave now or stay for one more reward” | [Game Ideation](skills/game-ideation/SKILL.md) | A one-page concept and the smallest experiment worth playing |
| Document a rule or revise an existing feature | [Game Design Docs](skills/game-design-docs/SKILL.md) | A linked design index, owning rules, player-facing specs, and implementation requirements |
| Make the feature playable or check how it behaves | [Game Feature Workflow](skills/game-feature-workflow/SKILL.md) | A scoped implementation or verification result grounded in the repository's specs |
| Integrate systems, build a vertical slice or verify a release | [Game Production](skills/game-production/SKILL.md) | A playable milestone, build evidence and remaining risks |
| Create, import or audit game assets | [Game Asset Production](skills/game-asset-production/SKILL.md) | Editable sources, runtime files and checks in context |

## How the skills fit together

```mermaid
flowchart LR
    Idea["Feeling or game idea"] --> Concept["One-page concept"]
    Concept --> Docs["Design docs and PRD"]
    Change["Existing design change"] --> Docs
    Docs --> Play["Feature implementation and checks"]
    Docs --> Assets["Asset production"]
    Play --> Build["Build integration and testing"]
    Assets --> Build
    Concept -. "Small experiment" .-> Play
    Existing["Existing project and feature request"] --> Play
```

Use the same feature IDs and acceptance criteria across code, assets and builds. A focused request can start at any step.

## Use in a project

```sh
npx skills add dogstar-skills/game-design-skills
```

1. On GitHub, open **Code → Download ZIP** and extract the archive.
2. From `skills/`, copy the whole folder for each skill you want into the appropriate folder in the **game project**. Keep its supporting files beside `SKILL.md`.

   | Agent | Project folder |
   | --- | --- |
   | Claude Code | `.claude/skills/` |
   | Codex | `.agents/skills/` |

3. Open your game project in the agent. Select the skill by name if the agent offers a skill picker, or include the name and the task in your message. The skill descriptions also help the agent select a skill from a natural-language request.

For platform details, see the [Claude Code skill guide](https://code.claude.com/docs/en/skills) and the [Codex skill guide](https://developers.openai.com/codex/skills).

### Project instructions

Add these rules to `AGENTS.md` for Codex or `CLAUDE.md` for Claude Code.

```md
For game development requests, read the relevant skills and name them before starting. Read only the linked guides that apply.
- Use game-ideation for concepts, core loops, experiment design and interpretation.
- Use game-design-docs for rules, balance data checks, feature specs, asset scope and PRDs.
- Use game-feature-workflow for focused prototypes, feature work, debugging, profiling and regression tests.
- Use game-production for architecture, integration, progress, next steps, milestones, builds, release decisions and patches.
- Use game-asset-production for art direction, asset creation, conversion, import and audits.
Reuse settled specs. When both design and implementation are requested, update the owning rule once through game-design-docs first.
If asked only to explain or verify, leave files unchanged.
```

## Worked example

[Residual Defense](examples/residual-defense.md) shows how one drone loadout rule moves from a player choice to a documented rule and a playable check.
