# Runx renewal-risk-judge skill

This repository is a minimal public source for the `renewal-risk-judge` runx
skill. It is intentionally scoped to one skill package so the hosted runx
URL-as-publish indexer can process it without scanning the full upstream runx
repository.

## Package

- Skill: `skills/renewal-risk-judge`
- Purpose: read-only renewal risk scoring with a human-approval save-plan lane
- Scope: no message sending, no payment operations, no customer contact

## Validation

The included fixtures and harness evidence are public, synthetic examples only.
They do not contain private customer data, tokens, cookies, or payment secrets.
