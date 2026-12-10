# CaseFile Salesforce pilot

CaseFile is a Salesforce Lightning app for reviewing already-approved loans. An auditor opens an audit case, reviews its evidence, and can ask an Agentforce employee agent to prepare a document request. The walkthrough below records a December 10, 2026 Developer Edition pilot. Microsoft Copilot Cowork remains the current Mortgate product under ADR-36. [Cowork package](../microsoft-cowork/) · [Historical Salesforce record](../docs/LEGACY-SALESFORCE.md)

## CaseFile pilot walkthrough

In an open audit case, select **Draft evidence request** under **CaseFile Audit Assistant**. The chat addresses the CaseFile employee agent with the open case ID. The agent calls the evidence-request action, which reads the inventory and logs the action against that case.

### A case with three missing documents

Case AC-000624 returned an unsent draft asking for the appraisal, recorded mortgage, and final title policy. The reviewer fills in the date and decides whether to send the request. In the same chat, asking which evidence items were missing returned the same three documents.

![Live CaseFile chat on synthetic case AC-000624. The draft lists the three required documents and leaves a date placeholder.](../docs/screenshots/casefile/evidence-request.png)

### A case with an empty inventory

On AC-000627 the same button reported that no documents were tracked. It asked the reviewer to add a tracked item before preparing a request. An empty inventory leaves the reviewer without the evidence needed to judge completeness.

![Live CaseFile chat on synthetic case AC-000627. The assistant explains that no documents are tracked and asks about adding evidence.](../docs/screenshots/casefile/empty-inventory.png)

Both screenshots show the chat panel captured from the Salesforce test org. The browser verification recorded one `Draft_Evidence_Request` action on each case. The pilot implementation was tested at revision `28ba215b6f1c`. [Workflow infographic](../docs/infographics/casefile/evidence-request.png)
