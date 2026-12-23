# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Help conceptual design | Ownership, models, rules, operations, screens and acceptance | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/help/presentation-record.md) |
| Help descriptor | Interface identifiers and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/help/artefact.json) |
| Capability standard | Public contracts, repository files and resources | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition standard | Composition and public resource contributions | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering standard | Engineering and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Security standard | Protection of access and data | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Personal data and storage | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and access standard | Permissions and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Presentation standard | Screens, help, messages and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| TypeScript package standard | Framework-independent entries | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Nuxt layer standard | Optional Nuxt layer | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| ADR-0001 | Capability repositories and composition shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0004 | Documentation placement | [ADR-0004-documentation-placement.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0008 | Independent layer delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capability layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, rich text, help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled layer specialisation | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | Framework-independent architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Outcome-directed machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Shared discovery | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Declaration schemas | Shape of the three JSON declarations | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |

## External specifications

Normative. The edition named is the one relied on. Listing them claims no certification or legal compliance.

| Entry | Governs | Reference |
|---|---|---|
| RFC 9457 | Problem details | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |
| BCP 47 | Language tags | [BCP 47](https://www.rfc-editor.org/info/bcp47) |
| Semantic Versioning 2.0.0 | Release versions and ranges | [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html) |
| WCAG 2.2 | Accessibility, level AA and criterion 3.3.5 | [Recommendation](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0 | Security verification | [Project page](https://owasp.org/www-project-application-security-verification-standard/) |

## Provider contracts and designs

Informative. The provider owns each; this contract states only what Help consumes.

| Entry | Governs | Reference |
|---|---|---|
| Rich Text contract | Safe formatted content | [CONTRACT.md](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error catalogue and projections | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Authorisation contract | Permission names and decisions | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| IAM Integration contract | Optional caller and decision composition | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| Publisher contract | Supplementary articles | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Audit contract | Evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Clock contract | Time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Reporting contract | Optional aggregate reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| UI contract | Shared components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Theme Manager contract | Theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Search design | Informs the search port until Search publishes a contract | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/search/services-record.md) |
| UI design | Safe-tree renderer and help markers not yet in the UI contract | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/ui/presentation-record.md) |

## Other

Informative.

| Entry | Governs | Reference |
|---|---|---|
| Architecture resource register | Authoritative links and editions of other external references, including the design's documentation standards | [RESOURCES.md](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) |
| Nuxt layers | How the optional layer is extended | [Nuxt documentation](https://nuxt.com/docs/getting-started/layers) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
