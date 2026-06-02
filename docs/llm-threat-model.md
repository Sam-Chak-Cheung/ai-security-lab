# LLM Threat Model

## System Overview

An LLM application commonly includes users, prompts, model providers, system instructions, retrieval data, tools, logs, and downstream business workflows.

## Assets

- Sensitive user data
- System prompts and policy instructions
- Retrieval knowledge bases
- Tool credentials and integrations
- Generated outputs and decision records
- Audit logs and safety telemetry

## Threat Areas

- Prompt injection through user input or retrieved content
- Data leakage through prompts, responses, logs, or integrations
- RAG poisoning through untrusted or poorly governed content
- Insecure plugin or tool invocation
- Unsafe output handling in downstream systems
- Excessive automation without human approval

## Control Considerations

- Define trust boundaries for user input, retrieved content, tools, and outputs.
- Use least privilege for tool access.
- Apply allowlists and parameter validation for sensitive actions.
- Keep human approval for high-impact decisions.
- Monitor prompt, retrieval, and tool activity.

## Disclaimer

This project is for educational and defensive security purposes only.
