# Help

Help brings each part of an application's own guidance together and shows it for the current task, release, language and rights: a Help Centre, help beside the task, guided steps and, where selected, full-text search.

This repository contains the public contract and declarations only, without implementation or release.

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative in which AI does the principal architecture, development, testing, security assessment and documentation, under human direction. The project owner decides requirements, governance, acceptance and releases. Every contribution meets the same standards, whatever its origin; the method is the *Development protocol* entry in [Resources](RESOURCES.md).

## What the contract provides

- A simple way for any package to ship help as files, with no dependency on Help.
- Build-time checks and a release-matched corpus.
- Context-aware lookup, browsing, guides and coverage, filtered by the caller's current rights.
- A framework-independent TypeScript service, with an optional Nuxt layer for HTTP routes and screens.

It does not write, publish or translate content, and it grants no access.

## Using it

A source adds a `help/` directory. A host selects the resources, supplies the caller, area and language, and composes Help once; protected help, supplementary articles and search need further providers. The core needs Node and the Rich Text and Error Normalisation packages; the screens also need Nuxt, UI and Theme Manager. See [Contribute help](CONTRACT.md#contribute-help), [Install](CONTRACT.md#install) and [Host passes](CONTRACT.md#host-passes). Consumers and test doubles need only the [public contract](CONTRACT.md).

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md), [changelog](CHANGELOG.md) and [resources](RESOURCES.md)
- [Licence](LICENSE)
