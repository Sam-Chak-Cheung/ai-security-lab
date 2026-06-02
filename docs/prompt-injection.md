# Prompt Injection

Prompt injection occurs when untrusted input attempts to override or manipulate application instructions, business rules, or tool behaviour.

## Defensive Review Questions

- Which parts of the prompt are trusted instructions and which parts are user-controlled?
- Can retrieved documents contain instructions that affect model behaviour?
- Are tool calls constrained by policy, validation, and approval gates?
- Are sensitive actions separated from ordinary chat responses?
- Are safety events logged and reviewed?

## Defensive Controls

- Treat user input and retrieved content as untrusted data.
- Isolate instructions from content.
- Validate tool parameters before execution.
- Use human approval for sensitive transactions.
- Limit the model's access to secrets, credentials, and privileged actions.

## Disclaimer

This project is for educational and defensive security purposes only.
