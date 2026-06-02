# AI Security Lab

## Purpose

This defensive security reference provides a practical learning lab for AI and LLM security risks, control design, and governance considerations.

## OWASP Top 10 for LLM Applications

Use the OWASP Top 10 for LLM Applications as a reference point for identifying common AI application risks and designing appropriate controls.

## AI Security Risks

- Prompt injection
- Data leakage
- RAG poisoning
- Insecure plugin or tool use
- Model output handling
- Excessive agency
- Weak human approval controls
- Inadequate logging and monitoring
- AI governance gaps

## Demo Labs

The examples are safe, text-based demonstrations intended to support awareness, design review, and defensive control discussion.

## Defensive Controls

- Keep system instructions and business rules separate from user-controlled content.
- Validate and constrain tool use.
- Review retrieval sources and data provenance.
- Apply data minimisation to prompts and outputs.
- Require human approval for sensitive actions.
- Log AI application decisions, tool calls, and safety events.
- Establish governance for model selection, risk assessment, and monitoring.

## Disclaimer

This project is for educational and defensive security purposes only. It is a starter toolkit and is not production-ready without validation and environment-specific design.
