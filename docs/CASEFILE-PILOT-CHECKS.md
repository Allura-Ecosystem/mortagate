# CaseFile pilot checks

The December 10, 2026 checks used synthetic cases in a Salesforce Developer Edition org. The browser reviewer had administrator access. A separate Salesforce rollback test exercised the pilot reviewer’s restricted permissions. The screenshots in the [walkthrough](../force-app/README.md#casefile-pilot-walkthrough) show what the administrator saw. ADR-36 identifies Microsoft Copilot Cowork as the current Mortgate product.

## Case access and conversation scope

The controller checks case visibility in Salesforce user mode before calling the employee agent. A rollback test asked a normal question about an existing case outside the pilot reviewer’s allowed records. Salesforce denied the request before an agent invocation or write. Approved-case reads and repeated draft requests succeeded under the same reviewer identity.

When a conversation starts, the server records its fingerprint, creator and case. Follow-up requests must match all three. Apex tests exercised a valid continuation, an unrelated case, an altered continuation and an obsolete session. The controller checks explicit CaseFile numbers and Salesforce case IDs in the question and response. The draft shortcut passes the open record ID directly to Apex. In free-form chat the employee agent selects its action and Apex input from conversational context. Coverage is limited to the tested references and actions. Binding arbitrary natural-language references to a case remains an open architecture question.

## Receipt coverage

The evidence action records an intent and links its initial and outcome events to that intent. The sample below uses synthetic case numbers in place of the underlying Salesforce record IDs and a reviewer role in place of a personal identity. The action version identifies the Apex evidence action. The active CaseFile employee agent was version 3. The follow-up list action did not record an action version in this test.

| Attempt | Open case and action input | Reviewer | Evidence action version | UTC on December 10 | Linked audit entries | Outcome |
|---|---|---|---|---|---|---|
| Draft | AC-000624 | Test administrator | 1.0.1 | 16:41:37 | AL-000039 · AE-000092 → AE-000093 | Success |
| Empty inventory | AC-000627 | Test administrator | 1.0.1 | 16:41:55 | AL-000041 · AE-000097 → AE-000098 | Partial |
| Retry after restoring network | AC-000627 | Test administrator | 1.0.1 | 16:42:08 | AL-000042 · AE-000099 → AE-000100 | Partial |
| Free-form Agentforce request | AC-000624 | Test administrator | 1.0.1 | 16:42:25 | AL-000044 · AE-000104 → AE-000105 | Success |

All three rows record `Draft_Evidence_Request`. The underlying events carry the reviewer identity and the same linkage to the intent record. **Partial** on the empty inventory means the action returned checklist guidance. The same-case follow-up selected `List_Missing_Evidence`.

## What the browser verified

- Switching from AC-000624 to AC-000627 in the same Lightning tab cleared the prior conversation. Asking about AC-000624 from AC-000627 showed a scope notice. Neither case gained an action entry for the rejected question.
- Simulated network loss before submission left the question available for retry. Neither case gained an action entry while offline. After reconnection, **Send message** executed a fresh draft request and produced its own linked events.
- The first retry test exposed a cached answer with no fresh action entry. A candidate agent revision also returned an empty-inventory explanation on a populated case without calling the action. That revision was deactivated. The corrected draft shortcut returns the Apex evidence action’s recorded result directly, including on retry. Free-form Agentforce drafting was tested separately.

## Limits of the evidence

The receipt pairs identify individual invocations. A timeout after server execution could still produce two receipts if the user retries. Cross-request deduplication and a durable failed-action receipt after a server-side rollback remain unverified. Four historical summary entries on these pilot cases predate the paired receipts. The observed browser run used the test administrator. The restricted reviewer’s own browser and independent mortgage-QC acceptance remain open.

The implementation deployment passed 197 Apex tests. Six evidence-action tests passed on the final wording revision. All 92 Lightning tests passed, as did nine Salesforce check-only tests covering restricted access and the evidence action.
