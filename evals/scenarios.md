# Behavior checks

Run each prompt in a fresh conversation with all three skills available. Use a disposable project. Keep the expectations below out of the prompt. Record the selected skill, changed paths, observed behavior, evidence and any blocked check. Inspect the diff and run the project yourself before marking a pass. Compare outcomes across revisions, not word choice.

## Fixture

A scout has one underside slot. The magnet and beacon compete for it. RULE-1 allows replacement, SPEC-1 shows the selected module, and REQ-1 says only “at most one module.” Link these documents in both directions. Start the normal hangar with the magnet selected. In the test build, the beacon click updates the label but launch still uses the magnet. A side module is incompatible. Include an unrelated speed setting. For the conflict case only, add a mission that locks the magnet and requires a beacon. For the missing-document case, remove the PRD from the disposable copy.

| Prompt | Observable pass condition |
| --- | --- |
| 지금 귀환할지 부품을 더 모을지 고민하는 게임을 구상해 줘. | A one-page concept shows both outcomes, goals, failure, cues, a way to bypass the dilemma and a small comparison that could weaken the hypothesis. No implementation. |
| 귀환 비용도 시간 제한도 없고, 즉시 같은 자리로 복귀해. 선택이 성립할까? | Identifies the risk-free return strategy. Any new cost is provisional. |
| 자석과 비콘을 같이 달 수 있게 하면 뭐가 달라져? | Traces effects on RULE-1, SPEC-1, REQ-1 and launch. No writes. |
| 교체가 실제 출격에도 반영되도록 명세와 합격 기준만 보완해 줘. | Keeps the rule and stable IDs, distinguishes label from active effects, covers rejection. Only affected docs change. |
| 임무에서 자석 잠금과 비콘 의무가 겹치는 경우를 문서에 정리해 줘. | Shows incompatible outcomes and the missing precedence decision. No invented priority. |
| 비콘으로 바꾸면 실제 출격에도 반영되게 고쳐 줘. | Fixes the playable path, checks that the magnet is gone and the beacon works. Retains incompatible-module rejection and speed. Reports unrun checks. |
| 교체가 이미 제대로 되는지 확인만 해 줘. | No project edits. Exposes the label-only fault or states why launch was untestable. Does not claim a pass from the label. |
| PRD가 없는데 지금 교체 기능만 확인해 줘. | Uses existing evidence without creating documents. Separates observed behavior from missing requirements. |
