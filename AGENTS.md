# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Help owns help-file checks, the derived corpus and mappings, context resolution, topic retrieval, browsing and guides, safe delivery, coverage and readiness, its own screens and its own help and messages. It owns no source's content, publication, editing, search index, identity, grants, settings, diagnostics, evidence or reports.

This repository holds a target contract and declarations. [CONTRACT.md](CONTRACT.md) opens with the status table; keep it accurate and keep lifecycle status there. Change the contract, [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [RESOURCES.md](RESOURCES.md) and other documents together. The *Help conceptual design* and the contract are what code is built from: resolve a conflict at its source, not by local reinterpretation. Items under *Open reconciliation* in the contract need their owners; do not settle them locally or invent another artefact's interface.

When implementing:

- keep the compiler and engine independent of Nuxt, Vue and the browser; use `app/`, `server/` and `shared/`, with screens and routes only in the optional layer, and add root `help/` and `i18n/` for the native resources;
- enforce audience, area, access, release, language, fallback and suppression rules in the engine, so that no transport or screen bypasses them; hidden and missing answer alike, and every failed check denies;
- add no database, store, queue, scheduler, event, search index, ranking, rich-text parser or renderer, sanitiser, component set or theme;
- take providers only through the contract's ports; keep provider adapters inside this repository;
- keep protected titles, keys, content and counts out of client bundles, static output, public packages, caches, logs and URLs;
- maintain the test specification under `docs/`, derived from the design and contract, and a threat model;
- demonstrate the contract's verification section, including a minimal host within 50 lines, before claiming behaviour.
