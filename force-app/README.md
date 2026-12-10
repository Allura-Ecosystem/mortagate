# CaseFile Salesforce pilot

CaseFile is a Salesforce Lightning app for reviewing already-approved loans. An auditor opens an audit case, reviews its evidence, and can ask an Agentforce employee agent to prepare a document request. The walkthrough below records an experimental December 10, 2026 Developer Edition pilot. Microsoft Copilot Cowork remains the current Mortgate product under ADR-36. [Cowork package](../microsoft-cowork/) · [Historical Salesforce record](../docs/LEGACY-SALESFORCE.md)

## CaseFile pilot walkthrough

In an open audit case, select **Draft evidence request** under **CaseFile Audit Assistant**. **Send message** submits a follow-up question to the assistant. Borrower outreach requires the reviewer to use the authorized communication channel. The shortcut runs the evidence-request Apex action with the open case ID and displays its recorded result. Free-form questions go to the CaseFile Agentforce employee agent. A follow-up about a draft uses the saved outcome for that reviewer and case.

### A case with three missing documents

Case AC-000624 returned an unsent draft asking for the appraisal, recorded mortgage, and final title policy. Before any outreach, the reviewer chooses the authorized recipient, sets the response deadline, and reviews the wording. In the same chat, asking which evidence items were missing returned the same three documents.

![Live CaseFile chat on synthetic case AC-000624. The draft lists the three required documents and leaves recipient and deadline placeholders.](../docs/screenshots/casefile/evidence-request.png)

### A case with an empty inventory

On AC-000627 the same button reported that no documents were tracked. The reply says file completeness was not assessed. The reviewer must reconcile the inventory with the applicable required-document checklist. Adding a single item cannot establish completeness.

![Live CaseFile chat on synthetic case AC-000627. The assistant explains that no documents are tracked and asks for checklist reconciliation.](../docs/screenshots/casefile/empty-inventory.png)

Both screenshots show the chat panel in the Developer Edition test org. The pilot implementation revision was `f99c9a5804d2`. [Workflow infographic](../docs/infographics/casefile/evidence-request.png) · [Test results and sanitized action receipts](../docs/CASEFILE-PILOT-CHECKS.md)
