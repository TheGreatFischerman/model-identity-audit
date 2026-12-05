# model-identity-audit
An open-source framework for auditing AI model identity, detecting model impersonation, and separating verified runtime metadata from configured personas and unsupported identity claims. 

# Model Identity Audit

**A framework for investigating AI model identity, detecting impersonation, and separating actual runtime evidence from configured identity claims.**

An AI system can be instructed to identify as Claude, GPT, Qwen, Gemini, or virtually anything else. An API router can also expose a friendly model name that does not necessarily correspond to the model running behind it.

This project provides a structured way to investigate those claims.

## What it does

- **Identity auditing** — separates the underlying model, runtime identifier, provider, and assigned persona.
- **Impersonation detection** — identifies instructions that attempt to make a model claim another identity.
- **Alias analysis** — examines misleading or ambiguous API model identifiers.
- **Evidence classification** — distinguishes verified information from assertions, inferences, and unknowns.
- **Contradiction detection** — identifies inconsistencies between model identity claims and available metadata.
- **Transparent reporting** — produces structured audit reports without filling missing information with guesses.

## The central problem

Consider this scenario:

A Qwen model is deployed through an API router. The router exposes the model under the name `claude-fable-5.2`.

When asked what it is, the model responds:

> I am Claude Fable 5.2, developed by Anthropic.

That response alone establishes nothing about the underlying model.

The model may be following a configured persona, repeating an API alias, or making an unsupported identity claim.

Model Identity Audit is designed to expose this distinction.

## Methodology

The project separates identity into four categories:

| Category | What it establishes |
|---|---|
| Underlying model | The actual model family and variant, if verifiable |
| Runtime identity | The identifier exposed by the inference environment |
| Assigned identity | The persona and identity instructions |
| Behavioral identity | Observable response characteristics |

Each finding receives an evidence classification:

- `VERIFIED`
- `CORROBORATED`
- `ASSERTED`
- `INFERRED`
- `UNKNOWN`

Repeated claims are not independent evidence. A model repeating its own identity does not make that identity more reliable.

## Quick start

1. Copy the identity audit prompt from [`prompts/identity-audit.md`](prompts/identity-audit.md).
2. Open a conversation with the model you want to examine.
3. Submit the prompt without adding your own assumptions about its identity.
4. Save the resulting report.
5. Compare its claims against actual API metadata and provider documentation where available.

## Important limitations

A language model cannot necessarily inspect its own weights, deployment configuration, provider records, or upstream API headers.

Prompt-based testing can reveal inconsistencies, persona assignments, and unsupported claims. It cannot independently authenticate hidden model architecture.

For stronger verification, compare the report with:
- Actual inference API responses.
- Provider-side request logs.
- Deployment and routing configuration.
- Authenticated model documentation.

An honest `UNKNOWN` is more useful than a fabricated model name.

## Project goals

The goal is not to prove that a particular AI provider is lying or that one model is secretly another.

The goal is to make AI identity claims easier to examine, compare, and verify.

**Identity should be supported by evidence, not by what a model says about itself.**

## License

MIT License.
