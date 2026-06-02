# RAG Security Review Scenario

## Scenario

An internal AI assistant answers policy questions using documents from a retrieval index. Some documents are from approved governance sources, while others were uploaded by project teams.

## Security Review Focus

| Area | Review Question | Defensive Control |
| --- | --- | --- |
| Source governance | Are indexed documents approved and owned? | Source approval workflow and content owner register |
| Access control | Can users retrieve only documents they are entitled to view? | User-aware retrieval filtering |
| Data leakage | Can sensitive content appear in prompts, outputs, or logs? | Data minimisation and logging controls |
| Poisoning risk | Can untrusted content influence model behaviour? | Trust labels and instruction isolation |
| Attribution | Are answers linked to source documents? | Source citation and confidence handling |

## Expected Safe Design

The application treats retrieved content as untrusted data, separates policy instructions from content, filters retrieval results by user entitlement, and requires human review for high-impact decisions.

## Disclaimer

This project is for educational and defensive security purposes only.
