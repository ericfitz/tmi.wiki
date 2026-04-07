# Timmy AI Assistant

Timmy is TMI's conversational AI assistant for threat model analysis. It is scoped to a single threat model and reasons over the model's data — assets, threats, diagrams, documents, repositories, and notes — to help users understand, analyze, and improve their threat models.

[Development demo video](https://youtu.be/CXW6PCrnZ1Q) (YouTube)

## Purpose

Timmy is inspired by Google's NotebookLM: a "grounded" chat that reasons over specific sources rather than answering from general knowledge alone. Users control which sub-entities are included in the conversation via the `timmy_enabled` flag on each sub-entity, allowing them to focus the discussion on relevant material.

## Problems Timmy Solves

### Threat models are dense and hard to reason about holistically

A mature threat model has dozens of assets, threats, data flows, and supporting documents. Humans struggle to hold all of that in their heads simultaneously. Timmy can synthesize across the full model and surface connections, gaps, or inconsistencies a person might miss.

### Security review is bottlenecked on expert availability

Not every team has a senior security reviewer on hand. Timmy acts as an always-available collaborator — it can't replace a human reviewer, but it can help teams self-serve on initial analysis, ask better questions, and arrive at a review better prepared.

### Threat modeling artifacts are underutilized after creation

Teams build threat models and then rarely revisit them conversationally. Timmy makes the model queryable: "What are the highest-risk data flows?", "Which assets lack mitigations?", "Summarize the threats related to authentication."

### Onboarding to an existing threat model is slow

A new team member or reviewer joining a threat model has to read through everything. Timmy can provide guided summaries and answer targeted questions, dramatically reducing ramp-up time.

## How Users Interact with Timmy

A user navigates to a threat model's chat page, sees their sources (sub-entities) in a sidebar, toggles which ones to include, and has a conversation. They can ask Timmy to:

- **Analyze threats** — identify highest-risk areas, evaluate threat severity, assess coverage
- **Identify gaps** — find assets without threats, threats without mitigations, incomplete data flows
- **Explain data flows** — summarize how data moves through the system based on DFD diagrams
- **Suggest mitigations** — recommend security controls based on identified threats
- **Summarize content** — provide overviews of the threat model or specific sub-entities
- **Answer questions** — respond to targeted queries about any aspect of the threat model

Previous chat sessions are preserved and can be resumed.

## Related Issues

- Server backend: [ericfitz/tmi#214](https://github.com/ericfitz/tmi/issues/214)
- Client UX: [ericfitz/tmi-ux#293](https://github.com/ericfitz/tmi-ux/issues/293)
