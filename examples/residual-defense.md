# Residual Defense — One mechanic across three skills

The player defends a turret while sending a drone out to collect parts. Changing the drone's frame should change how the player approaches that trip.

```mermaid
flowchart LR
    A["Concept: different routes"] --> B["Design: different slots"]
    B --> C["Spec: visible choices in the hangar"]
    C --> D["PRD: test valid and rejected choices"]
```

| Step | Example output |
| --- | --- |
| **Game Ideation** | “Do I take a drone built to collect parts from farther away, or one built to return faster?” Compare how far players travel from the turret during the same wave. |
| **Game Design Docs** | The scout has underside and rear slots. A magnet and a recovery beacon both use the underside slot, so the player picks one. The hangar shows only compatible choices. |
| **Game Feature Workflow** | Follow the loadout requirement to the hangar and test it through the normal launch flow. Changing from magnet to beacon replaces the magnet. A scout cannot equip a side module. |

The example shows the same decision at three levels of detail. The design notes explain the rule, the player-facing spec describes the hangar experience, and the implementation PRD makes the outcome checkable.
