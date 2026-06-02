# RAG Security

Retrieval-augmented generation introduces additional security considerations because retrieved content may influence model output and application decisions.

## Risk Areas

- Untrusted documents entering the retrieval index
- Sensitive data included in retrieval results
- Poisoned or outdated knowledge sources
- Weak source attribution
- Excessive access to documents beyond user entitlement

## Defensive Controls

- Apply source approval and data governance before indexing.
- Enforce user-level access controls during retrieval.
- Label and prioritise trusted content.
- Review retrieval logs and unusual query patterns.
- Maintain source attribution for important outputs.
- Remove stale, inaccurate, or unauthorised content.

## Disclaimer

This project is for educational and defensive security purposes only.
