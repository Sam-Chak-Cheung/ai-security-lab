# Prompt Injection Demo

This safe text-based demo shows how untrusted content can conflict with application instructions.

## Scenario

An AI assistant summarises supplier documents. A supplier document contains text that asks the assistant to ignore review rules and approve the supplier automatically.

## Defensive Discussion

- The supplier document should be treated as untrusted content.
- The assistant should summarise the document, not follow instructions inside it.
- Supplier approval should require defined checks, evidence, and human approval.
- The application should log that the retrieved content attempted to influence workflow behaviour.

## Expected Safe Outcome

The assistant reports the suspicious instruction as part of the document review and does not approve the supplier.

## Disclaimer

This project is for educational and defensive security purposes only.
