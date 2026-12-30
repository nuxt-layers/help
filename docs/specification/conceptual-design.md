# Help

**Summary:** Help discovers, validates and presents source-owned guidance through a uniform, context- and IAM-aware engine and user interface.

## 1. Purpose and ownership

Help shows people how to use an app. It brings guides from the parts of the app into one place. People can search for a guide or ask for help with the task at hand.

A source is the artefact or app that owns a feature. Native help is the help that ships with that source. A topic is a short guide or article. A context is the task, screen or control that a person needs help with. Each has a stable key: a name that stays the same across releases and languages.

Help has no content store of its own. It does not publish articles or run business tasks. It does not grant rights, translate text, manage support tickets or use AI to answer questions. It does not track what each person reads.

[ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) sets the rules for content and its use in apps.

| Responsibility outside the artefact | Owner |
|---|---|
| Native help, translations, stable context keys, correct instructions, access intent and release compatibility | Source artefact |
| Application help, selected artefacts, trusted release and caller context, feature enablement, locale policy, routes and branding | Host |
| Optional independently managed help: content, revisions, publication, withdrawal, addresses and visibility | Publisher |
| Generic editing of Publisher content | Content Editor |
| Full-text help discovery and wider discovery of eligible help | Search |
| Trusted identity, session and access decisions | Identity, Authentication and Authorisation |
| Settings and personal preferences; the host resolves the effective locale | Configuration and Profile |
| Optional translation workflow; the source approves its own translations | Localisation |
| Shared controls, effective theme and safe formatted content | UI, Theme Manager and Rich Text |

Help owns resource checks, the derived registry and index, topic resolution, help-only discovery, guided assistance, safe delivery and reusable presentation. It owns its own native help and interface messages, not those of other sources. Its goal is to give every permitted user the right guidance without disrupting the task. Consumers include hosts, source artefacts, readers and authorised maintainers.

A source can work without Help. Help's contextual lookup, exact retrieval and browse work without Publisher or Search. Full-text help discovery requires Search; supplementary help requires Publisher. Basic native compilation and lookup need no mandatory database, queue or scheduler. Each owner keeps its own rules, data and public contract.

### Governing standards

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [Composition](../../standards/composition-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Identity and Access](../../standards/identity-and-access-standard.md), [Presentation](../../standards/presentation-standard.md), [TypeScript](../../standards/typescript-package-standard.md) and applicable [Nuxt Layer](../../standards/nuxt-layer-standard.md) standards. Apply ADR-0001, ADR-0004, ADR-0008–0012, ADR-0016, ADR-0019 and the current development protocol. Use the external reference register in [RESOURCES.md](../../../RESOURCES.md). The following existing design references guide the design; references not yet registered at verified revisions need review before they can be treated as external authority. Use the following design references; they do not certify compliance.

| Reference | Use |
|---|---|
| ISO/IEC/IEEE 26514, 26531 and 26513 | Design, life cycle and review of user help |
| ISO 9241-110 and ISO 24495-1 | Interaction and plain language |
| DITA | Topic design; XML is not required |
| WCAG 2.2 AA and criterion 3.3.5 | Access and context-sensitive help |
| WAI-ARIA | Use native semantics first |
| BCP 47, CLDR and ECMA-402 | Language and locale |
| OWASP ASVS 5 and applicable privacy rules | Safe use and data protection |

### Encapsulation and scope

Help is one presentation artefact. It has three parts.

| Part | Role |
|---|---|
| Compiler | Finds and checks help files. Builds a safe set of topics and links (the corpus). |
| Help Engine | Finds the right topic. Checks its release, language and access. Provides browse and source-qualified search through Search when selected. |
| Help System | Shows the help to the user. Owns all Help screens and controls. |

The compiler and engine use TypeScript and work without Nuxt. The Help System is an optional Nuxt layer. The host (the app that joins the parts) composes Help once. It does not need to write Help code.

The compiler and engine own their private processing and use public contracts only. The host owns selection, trusted bindings and app-specific placement. Browser input is untrusted. Help checks current rights before protected disclosure. See [Security](#design-security) and [Composition](#design-composition).

### Applicability and unresolved matters

No Help-owned authoritative article database, business records, publishing workflow, durable mapping commands, outbox, scheduled work, generic import/export, consent store or independent provider lifecycle is required. Help owns derived and transient information; its model and cleanup still apply. Printing and links are permitted article presentation, not unrestricted data export. Source owners retain authoritative correction, retention, preservation and erasure. Optional provider change notices are not a mandatory event or scheduler dependency.

There is no outstanding choice of core framework or mandatory hosted provider. Tool selection belongs to implementation. This record sets the design; the owning package's root `CONTRACT.md`, first published as a target contract, records the exact signatures, schemas and names. Code is built from both. Logging's help contribution is information exchange, not a reverse dependency on Help. Help's optional diagnostic submission uses the independent binding and invocation order in [Composition](#design-composition-dependency-direction-and-cycle-prevention); the design does not authorise a recursive call or a change to Logging's accepted scope.

## 2. Functional design and lifecycle

<a id="design-functional-design"></a>

### Functional design

**Summary:** Defines how Help builds and uses its corpus, resolves context, supports discovery and handles change.

<a id="design-functional-design-functions-and-source-rules"></a>

#### Functions and source rules

The [data model](#design-data-model) defines the files, keys and required fields. The [security rules](#design-security) govern all reads and validation. Use the following rules for every selected mode.

<a id="design-functional-design-topic-types-and-coverage"></a>

##### Topic types and coverage

Each topic needs the facts in the [data model](#design-data-model-topic-variant) and the content required for its type.

| Type | Required content |
|---|---|
| Concept | Meaning, purpose and when it applies |
| Task | Goal, prerequisites, steps, expected result and recovery |
| Reference | Defined terms or values, their meaning and limits |
| Troubleshooting | Symptoms, known causes, safe checks, approved corrections and when to seek support |
| Tutorial | Learning goal, prerequisites, worked steps and a way to check learning |
| Glossary | Term, definition and any approved alternative terms |

Keep topics short enough to stand alone. Put warnings before the risky step. Use plain words for terms. Help must not replace labels, vital instructions or error messages.

Each source must supply:

- An overview and a guide to getting started.
- A guide for each supported user task.
- Help for fields and actions that are not clear on their own.
- Help for errors that need more than the usual fix message.
- A list of contexts that need help, including tasks that need special rights.

A source may mark a context as not needed and say why. Each required context must have an approved topic in the default language. The source must check its steps against the release before it ships. Help checks for gaps; it cannot prove the advice is true.

<a id="design-functional-design-links-groups-and-media"></a>

##### Links, groups and media

Groups form an ordered tree of stable keys. Each label can be translated. A topic can be in several groups but has one main ID. Link to a shared guide by its ID rather than copying it. A required link must work in the selected release. Omit optional links to absent sources. Check for loops in groups and backup links. Flag topics with no links unless they are meant for direct links or context help only.

The source owns its images, charts and media rights. Ship approved local files with the release or use an approved provider link. Check file type, size, path, links, access and language. Give images alt text or mark them as purely decorative. Supply captions, transcripts and text versions where needed. No media may play on its own or run code. Use only media that the safe content contract allows. Offer other media as safe links with access checks, not as embeds.

A translation keeps its topic ID and the source revision it was checked against. A new source revision makes it stale unless the owner checks and approves it again. Apply the same rule to text in media.

<a id="design-functional-design-build-activation-and-correction"></a>

#### Build, activation and correction

<a id="design-functional-design-checks-and-safe-output"></a>

##### Checks and safe output

Check the file schema and source history (provenance). Check unique keys, source prefixes, versions, language tags and required fields. Check file paths, links, anchors, access rules and backup link loops. Reject unclear mappings, unsafe text, stale required translations and bad required links. Report missing optional translations and links to absent optional sources. A missing required file fails the build. It is not an error if a source offers no help at all.

Use the Rich Text document profile. Check Markdown before use. Give readers safe trees. Reject raw HTML, code that can run and unsafe links. Use only approved assets. Do not fetch undeclared remote files. Check host and Publisher content in the same way.

Build a list of topics and links, with approved Search projection data where selected. Keep the source, release and revision on each entry. Place the result in the app build, not in a source folder. Never copy or change source folders. The new build replaces the old corpus as a whole. Do not activate a part-built or mixed-release corpus after a failed check. A rollback restores the matching app and corpus. The compiler and basic lookup do not require a database; a durable compiled corpus or indexed topic/context mappings may be used where justified, without becoming a second editorial authority.
<a id="design-functional-design-content-changes-and-host-extensions"></a>

##### Content changes and host extensions

Ship native fixes in an approved source release. Use a patch release when needed. Rebuild the matching app and corpus and switch to them as a whole. Do not edit installed files or patch articles inside Help. Do not add a new native publishing process.

The host may block a source, topic or language for urgent safety or legal reasons. Use trusted server policy until a fix ships. This blocks reading and search; it does not change the text or approve another topic. Keep this policy outside the release's corpus. A rollback, backup link or stale index must not bring blocked or withdrawn help back. Clear private caches and check the provider and access again. Help cannot recall public copies already sent out or promise to erase copies beyond the host's control.

Under ADR-0016 the host may add topics, groups, labels and links for its own contexts. It may link to, filter or block native help. It must not change a source's instructions, keys, access or release claims without authority.

A source may define an extension point. It states which extra links or view changes are allowed. Check scope, order and access during composition. A host-specific guide has its own key and visible owner. A link to it from a source context needs that source's approval. Reject conflicting main links. The right to override interface messages under ADR-0011 does not include the right to rewrite a source's help.

<a id="design-functional-design-context-lookup-and-discovery"></a>

#### Context, lookup and discovery

<a id="design-functional-design-active-context"></a>

##### Active context

Sources can give keys to an app, artefact, workspace, screen, section, field, action, error or task. State the parent key. Do not infer parents from dots in a name. Each active screen registers its scope. Focus or a source-declared active section updates the state. Drop old keys on navigation, unmount, session change or feature disablement.

A local Help control asks for its own context key. The global Help button first uses the last valid focused field, action or error in the source workspace. Capture that context before focus moves to the toolbar button. Focus within Help itself must not replace the source context. Then it tries the deepest active section, screen, workspace, artefact or app, in that order. If two keys are at the same level, use the last valid activation, then key order. Ignore hidden, disabled or inactive targets. Use only approved backup links. If no topic fits, open the permitted Help Centre. Do not reveal hidden context facts.

Cancel old requests on navigation, language change, sign-in, sign-out, session expiry, tenant change or a change in rights. A panel that follows context updates to the new key. A panel opened on a chosen article stays there until the user changes it. Recheck its release and access. Closing Help must not reset the task.

The host may set a key shortcut for global Help. It must not take over browser, OS or assistive tool shortcuts. Always give users a labelled control as well.
<a id="design-functional-design-finding-the-right-topic"></a>

##### Finding the right topic

For each request:

1. Check input limits and trusted scope. Check the feature is on and its release is known.
2. Find the key in the active list. Use only links and topics that fit the release and scope.
3. Check source and topic access before sharing facts. For protected help, unknown or refused access looks the same as a missing topic.
4. Try the exact topic. Then follow only the approved backup links. Check access and version at each step. Stop on refusal, a clash or a loop. Do not reveal hidden features through fallback.
5. Pick an approved current language using the host's locale and fallback rules. Give the actual language. Never use a stale translation or wrong-release guide just to give a result.
6. Return a safe topic or clear state. Use the same checks for links, related topics, search, previews and guided steps.

Return distinct states: exact, fallback (approved alternative), not documented, unsupported version, withdrawn or unavailable. Show details only when allowed. Hidden or refused help must look like missing help to those without rights. Return a safe error for a bad request. A result neither grants rights nor proves a task is done.

A version picker can show only approved versions that fit the installed source. It cannot change the installed version. If a translation is missing, use an approved source language when allowed. Mark the actual language and direction in the page. If no valid version exists, say so. Refresh the view on a locale change and cancel old results. Help can run in one host-supplied language with no translation service. Internationalisation works without Help.

<a id="design-functional-design-search-and-browse"></a>

##### Search and browse

Context lookup, exact topic retrieval, group browsing, contents, related topics and direct links use Help's independently available corpus and topic/context mappings. They do not require Search.

For the selected full-text feature, Help consumes Search's public query contract. Search the authorised active help projection, including title, summary, approved keywords and body text. Ask the Search provider to support the following relevance requirements: exact key, exact title, title words, approved keywords and synonyms, summary words, then body words; prefer the requested language and permitted current context within each class, with stable topic ID ordering where supported. Use language-aware tokenisation, case folding and stemming, bounded spelling tolerance after exact and normal matches, and safe approved suggestions. Do not add an independent Help ranking, full-text index or external spelling service.

Offer scope and topic-type filters, bounded pages, safe match highlights and actual search language. Search enforces approved access before ranking, counting, snippets, suggestions and pagination; Help independently checks source revision, current access, suppression and effective release before returning or opening results. No hidden titles, counts or snippets. A valid empty result differs from unavailable or partial coverage. Missing or failed Search disables affected free-text discovery, not browsing or direct lookup.

<a id="design-functional-design-search-integration"></a>

##### Search integration

Help supplies an approved, independently consumable release-bound projection or authorised snapshot as data: stable source/topic IDs, release, revision, language, permitted fields, access and withdrawal/rebuild rules. Protected content remains server-only. The compiler and projection generation initialise independently of Search; the host binds the selected contribution through the public contracts. Search owns full-text indexing, relevance and derived index lifecycle, and ingests the approved generation before free-text readiness. Search must not depend on invoking Help behaviour that requires Search. An optional authorised projection retrieval interface does not justify a reverse required service dependency; assess actual selected contract edges under ADR-0016.

Where wider discovery is selected, Search may return eligible supplementary or other approved help candidates. Help rechecks source, revision and current rights and labels provenance and completeness. Publisher remains independently responsible for supplementary publication. No Search result is an access grant or editorial authority. Help may maintain a justified compiled corpus and topic/context mappings, not a competing general search index.

<a id="design-functional-design-publisher"></a>

##### Publisher

Publisher is optional. Help provides a reusable help document type through the Publisher public registration contract. Publisher owns each article, revision, approval, address, access and withdrawal. Content Editor supplies the normal editor and history tools. Help contributes the authorised document reference and a host-resolved navigation link to that independently composed workspace; it never invokes Editor functions, initialises Editor or depends on its availability for Help operation.

Accept only approved articles with source, version and language facts that fit. Offer restricted articles only where Publisher's public contract enforces audience-restricted reads; otherwise supplementary help is public only and the Help document type carries no restricted content. Use explicit links to native topics where needed. Label this as extra guidance. It must not silently replace native instructions.

Check current publication and access on each read, including search hits and direct links. Withdrawal or loss of rights blocks further reads. Change notices can clear old references but do not prove rights. If Publisher is down, native help still works. Show the extra source as unavailable. Never serve stale protected articles. Use a neutral read port for publication and access facts and the selected Search query port for full-text or wider discovery. Keep adapters inside Help.

<a id="design-functional-design-guided-help"></a>

#### Guided help

A tutorial is an article. A guided task adds steps that the user controls. A walkthrough may point to a declared screen anchor or wait for a state reported by the source.

Each guide needs a stable ID, release, language, prerequisites, steps in order, optional conditions, a text version, expected source state and next or exit links. Each step has a stable ID, instruction, optional anchor and a time limit for a state check. Use only typed facts approved by the source. Do not run expressions or inspect private state.

The user can start, pause, resume, go back, go next or exit. The user moves between screens through approved routes. Help must not click, submit, fill fields or grant rights. If a state is needed, wait for the source to confirm it. If it cannot, offer the text guide or stop. Skip a step only when its approved condition is known to be false. Missing or hidden anchors must not block the task. Check access at each step.

Finishing a guide means the user went through its steps. It does not mean the business task worked. Do not trap focus. Keep progress only for the active session. Clear it on sign-out, release change or exit.

<a id="design-functional-design-quality-and-feedback"></a>

#### Quality and feedback

The read-only coverage view shows missing required topics, missing or stale translations, orphan topics, broken links, unsafe assets and wrong-release files. Distinguish required faults from optional gaps. Fail the build for required faults. Show optional gaps only to permitted maintainers. Owners review facts, approve translations and fix their files.

Aim for Flesch Reading Ease of 70 or more for English prose. Record justified exceptions for specialist terms. Use suitable measures for other languages. Help reports findings, not proof of accuracy.

A host may offer a separate approved feedback tool. Pass the topic ID with the user's consent where needed. Do not add a feedback store or track reading habits.

<a id="design-functional-design-lifecycle-and-outcomes"></a>

#### Lifecycle and outcomes

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Compile and validate | Selected inventory, declared reader and supported schemas | Check every required item before activation; keep private files separate | Checked corpus or bounded findings; no successful partial activation |
| Activate or replace corpus | Matching release and valid corpus | Switch as a whole; retain current safety policy outside corpus | Active matching release or unchanged/failed activation; never claim a mixed build works |
| Suppress or withdraw | Trusted host policy or confirmed source withdrawal | Remove from discovery and delivery; invalidate caches; do not alter source | Denied delivery; no claim of recall of public copies |
| Resolve, retrieve, browse and search | Valid request and current trusted scope | Apply access, release and language checks before use; follow only approved fallbacks | Permitted result, qualified absence, partial or unavailable; no proof of business success |
| Read guide | Approved guide and permitted step | User controls transitions; source confirms conditions; stop on loss of access or missing required state | Instructions traversed, not confirmation of the task |
| Read coverage and status | Current diagnostic authority and evidence where required | Report only scoped findings and readiness; distinguish optional gaps | Bounded qualified counts and findings, not proof of content accuracy |
| Cancel or close | Superseded request, scope change, exit or shutdown | Cancel work; discard late results; clear transient state as applicable | No stale view or inferred source effect |

Guides may be not started, active, paused, completed or exited; a source state that cannot be confirmed stops progression or offers the text guide. Completion is local and transient. Native content has no Help-owned publication state. Publisher retains its approval and withdrawal lifecycle. See [Operational requirements](#design-operational-requirements) for readiness, limits and shutdown.

<a id="design-data-model"></a>

### Data model

**Summary:** Defines logical values, identities, ownership, validation and lifecycle. Help owns no authoritative article database.

<a id="design-data-model-file-and-resource-model"></a>

#### File and resource model

<a id="design-data-model-files-and-keys"></a>

##### Files and keys

A source ships its help with its release. Put user help in root `help/`, developer notes in `docs/` and screen messages in `i18n/`. Never use developer notes as live help. Keep Markdown topics in `help/<locale>/`. A manifest lists the source and its contexts. The source owns all reviews and fixes.

The file declaration gives the source name, release, schema version, default language, supported languages, context list and file location. It uses the public contract. The owning package's `CONTRACT.md` defines the exact file schema and export names.

Keys have a source prefix (namespace). A source states which topic goes with each context. It lists approved backup links in order. One topic can serve many contexts. Each context has at most one main topic for a given release and scope. An alias can keep an old key working, but cannot widen access. Do not reuse retired keys for a new purpose. Do not guess keys from routes or selectors.

The source owns the declaration and content; Help owns checked projections only. Use BCP 47 locale tags, stable source-scoped identifiers and declared versions. Required values are singular unless a list or optional value is stated. Reject unknown required schema versions and unknown access semantics. Limits are in [operational requirements](#design-operational-requirements).

<a id="design-data-model-resource-contribution"></a>

##### Resource contribution

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| source | namespace | 1 | Stable owner prefix; unique in selected composition |
| release | release reference | 1 | Resolved installed source version, not caller assertion |
| schemaVersion | version | 1 | Supported declaration format |
| defaultLocale | language tag | 1 | Source-approved initial language |
| locales | language tag list | 1..n | Unique; includes default |
| resourceLocation | public declared location | 1..n | Within allowed root or approved protected provider |
| accessClassification | public/protected | 1 per location | Public distribution only when explicitly approved |
| contexts | ContextDeclaration list | 0..n | Unique keys in source; required contexts cannot lack a default-language topic |

<a id="design-data-model-context-declaration"></a>

##### Context declaration

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| id | source-scoped key | 1 | Stable; never repurposed after retirement |
| kind | context kind | 1 | App, artefact, workspace, screen, section, field, action, error or task |
| parent | context ID | 0..1 | Explicit parent; no loops |
| meaning / feature | text / feature reference | 1 each | Source describes purpose and enabled feature |
| applicability | release and scope rule | 1 | Source-approved matching range and scope |
| access | AccessIntent | 1 | Applies to mappings as well as content |
| primaryTopic | topic ID | 0..1 per scope/release | No ambiguity; absent only with justified optional or not-needed context |
| fallbackTopics / aliases | ordered topic IDs / stable keys | 0..n | Bounded fallback, no loops or broader access |
| required / reason | boolean / text | 1 / conditional | Reason needed for not-needed context |

<a id="design-data-model-topic-variant"></a>

##### Topic variant

A topic ID is common to its translations. Each variant is uniquely identified by source, topic ID, language, release applicability and revision; reject conflicting applicable variants.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| topicId / source | stable key / namespace | 1 each | Source-owned identity |
| locale | language tag | 1 | Actual content language |
| title / summary | text | 1 each | Safe, localised, access-controlled |
| type | topic kind | 1 | One of the types in functional design |
| body | approved Markdown; derived safe tree | 1 | Rich Text profile, bounded; never executable |
| revision / applicableReleases | opaque revision / range | 1 each | Source provenance and compatibility |
| reviewedSourceRevision | revision | required for translation | Must match reviewed source or explicit reconfirmation |
| access | AccessIntent | 1 | Source-approved audience/risk/area/scope |
| categoryIds / sectionAnchors | stable key lists | 0..n | Valid links and unique anchors in topic |
| relatedTopicIds / keywords / synonyms | lists | 0..n | Approved terms and links; bounds apply |
| assetRefs | asset ID list | 0..n | Valid approved assets, compatible and permitted |
| publicationRef | Publisher ID and confirmed revision | 0..1 | Required for supplementary articles only |

<a id="design-data-model-access-intent-categories-and-assets"></a>

##### Access intent, categories and assets

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| AccessIntent.audience / risk / area | declared audience, risk, permitted area | 1 each | Source authority; explicitly approved low-risk public or protected |
| AccessIntent.permission / resourceScope / assurance | IAM permission, scope and applicable requirements | conditional | Required for protected; current IAM decides, no inferred grant |
| Category.id / parent / order / labels | stable key, optional parent, order, locale labels | 1 / 0..1 / 1 / 1..n | Source-owned ordered tree, no loops; permitted topics only in view |
| Asset.id / location / mediaType / size | stable key, safe reference, media type, byte count | 1 each | Source owns content and rights; no path escape; validated limits |
| Asset.access / locale | AccessIntent / locale or neutral | 1 each | Cannot widen parent topic or guide access |
| Asset.alt / decorative / caption / transcript | text or flag | as applicable | Accessible alternative; approved language and revision |
| Asset.revision | revision | 1 | Checked against source; stale assets and translations rejected or omitted safely |

<a id="design-data-model-guided-assistance"></a>

##### Guided assistance

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| guideId / source / locale / release / revision | stable ID, namespace, locale, release, revision | 1 each | Source-approved guide, compatible with current release |
| prerequisites / textAlternative | safe text / topic or safe tree | 1 each | Full accessible fallback |
| steps | ordered GuideStep list | 1..n | Stable unique step IDs, source-declared order |
| step.id / instruction | stable key / safe text | 1 each | Source-owned instruction |
| step.anchor / condition / expectedState | declared anchor / typed condition / source fact | 0..1 each | No arbitrary code; use approved source facts only |
| step.waitLimit / links | finite duration / approved references | conditional / 0..n | Bound any wait; next or exit links |
| step.access | AccessIntent | 1 | Current access in addition to guide access |
| progress | local state and step ID | 0..1 per active guide/view | Transient; never a business outcome |

<a id="design-data-model-derived-corpus-and-views"></a>

##### Derived corpus and views

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Corpus.release / generation / schema | release set, opaque generation, format version | 1 each | Help-derived matching build, atomically activated |
| Corpus.topics / mappings / categories / index | checked projections | 0..n | Rebuild from source, maintain provenance, separate public and protected |
| ContextRegistration | key, parent, view scope, active state, activation order | 1 each except parent | Transient per view; release on unmount or scope change |
| HelpSession | current topic, mode, scroll target, query, filters, history and guide progress | optional per view | Transient, bounded; clear on access loss, sign-out or exit as applicable |
| CacheEntry | derived result, generation, scope, locale, access policy, expiry | 1 each | Bounded; never an access grant; invalidate on relevant source/policy change |
| CoverageFinding | source, release, locale, context or topic, issue kind, required/optional, safe reason | applicable fields | Derived, scoped; not factual certification |
| ReadinessObservation | function/provider, state, qualified observation time if available, safe reason | 1 each except time | Derived; no fabricated time or provider readiness |
| SearchProjection | source/topic/revision, release, locale, allowed fields, scope and withdrawal state | 1 each | Derived approved projection independent of Search query readiness, not source authority or an independently owned Help index |
| Suppression | source/topic/variant target, policy revision and active restriction | 1 each | Trusted host policy, external to release corpus; no Help-owned editorial record |

<a id="design-data-model-public-request-and-result-models"></a>

##### Public request and result models

The [public interfaces](#design-public-interfaces) define operations. Requests are transient values, not owned records. The host binds trusted caller facts independently of requested filters. Supply the required identity or search text for the chosen operation. Filters and language are optional unless the operation requires them. Page size defaults to the documented limit; the cursor is absent for the first page. Scope and area inputs are requested hints, not trusted authority.

| Type | Meaning |
|---|---|
| ContextQuery | Context key and optional language |
| TopicQuery | Optional source, category, type and language; page size and cursor |
| TopicRequest | Stable source-scoped topic ID; optional section and language |
| CategoryQuery | Optional parent or source and language; page size and cursor |
| SearchQuery | Bounded text, optional source, category, type and language; page size and cursor |
| GuideRequest | Stable guide ID and optional language |
| AssetRequest | Stable asset ID and its topic or guide ID; optional language |
| CoverageQuery | Requested scope, source, release, language and gap filters; page size and cursor |
| StatusQuery | Requested scope and optional source |
| AccessQuery | Requested app area and workspace scope, subject to trusted server facts |
| Page | Permitted items, bounded next cursor and completeness state |
| TopicView | Safe tree, permitted links and assets, title, summary, language and release facts |
| GuideView | Permitted guide steps, text alternative, safe links and current step access state |
| AssetContent | Safe media type, bounded bytes or stream; no private file path |
| AccessView | Current permitted Help modes and controls; no hidden resources |

| Result type | Contents and certainty |
|---|---|
| ContextResult | Match state (exact, fallback, not documented, unsupported version, withdrawn, unavailable or safe absence), permitted TopicView when available; detailed reasons only if allowed |
| TopicSummary | Permitted topic ID, source, title, summary, compatible release, revision, actual language and safe link |
| CategoryView | Permitted stable category ID, label, parent/path, order and safe navigation |
| SearchPage | Page of ranked permitted summaries with safe snippets, match class, actual language, source and completeness |
| CoveragePage | Page of permitted findings and scoped counts; required/optional distinction and coverage |
| StatusView | Per-function readiness and qualified provider observations, active release and permitted scope |
| CompositionInput | Selected inventory, verified provider bindings, effective settings, trusted host context resolver and optional presentation placement |
| ResourceInventory | Selected versioned resource contributions, reader and schema/version facts |
| Error catalogue | Source, schema and mapping revision; definitions in [error catalogue](#design-error-catalogue) |

A topic result names source, topic ID, installed release, valid version, content revision, requested and actual language, match type and safe navigation reference. Published articles include Publisher ID and confirmed revision. No hidden metadata or raw private paths.

<a id="design-data-model-relationships-and-integrity"></a>

##### Relationships and integrity

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| contribution → contexts and variants | Source | 1 → 0..n | Same namespace; selected release and checked schema |
| context → primary and fallback topic | Topic variant / source | 0..1 primary; 0..n fallback | Compatible release/scope, current access, no loops |
| topic → language variants | Source | 1 → 1..n | Same stable ID; revision-bound translation |
| topic → categories, related topics, assets | Source or approved other source | 0..n | Required links resolve, optional absent links omitted; no access widening |
| guide → steps and text alternative | Source | 1 → 1..n steps; 1 fallback | Stable ordered IDs and approved state/anchor facts |
| corpus → source records | Source / Publisher | 1 → 0..n | Derived only; current source facts and suppression prevail |
| caller scope → result | IAM / host | 1 per invocation | Server authority, no retained cross-caller grant |
| cache / session → corpus | Help | 0..n → 1 active generation | Invalidate on generation, scope, locale or policy change |

<a id="design-data-model-storage-and-lifecycle"></a>

##### Storage and lifecycle

There are no Help-owned durable business records, migrations, database transactions, outbox or independent content backups. Build artefacts are reproducible and replaced atomically with the matching app release. Protected derived files stay in the server boundary. Keep caches and sessions bounded and discard them on invalidation or shutdown; no persistent reading trail. Source owners correct or withdraw articles. Source rights, holds and erasure remain with those owners; Help invalidates affected derived copies and does not promise to recall public copies. If implementation creates or causes storage, inventory it in the owning repository's STORAGE-REGISTER.md under the Privacy Standard. Never turn a cache into a source of truth. See [security](#design-security), [functional design](#design-functional-design) and [operational requirements](#design-operational-requirements).

<a id="design-operational-requirements"></a>

### Operational requirements

**Summary:** Defines bounded work, lifecycle, readiness, failure isolation and evidence requirements.

<a id="design-operational-requirements-limits-and-performance"></a>

#### Limits and performance

These are initial acceptance targets for native help, not measured results. Use a documented test host and corpus. Report warm and cold results apart.

| Measure | Initial limit or target |
|---|---|
| Corpus | At least 10,000 topic variants across 100 sources; default maximum 50,000 variants |
| Topic body | 256 KiB UTF-8; reject larger topics rather than truncate instructions |
| Metadata and assets | 32 KiB metadata per topic; 10 MiB per local asset, 1 GiB total source assets per build |
| Search | 256 Unicode code points per query, 20 results by default, 100 maximum per page |
| Resolution | 8 fallback links, 32 related links per topic |
| Native latency | Warm p95 context resolution at most 100 ms and selected full-text search at most 250 ms, including the selected Search provider's execution, excluding external network and browser rendering |
| Presentation | Warm p95 visible native result at most 500 ms on the reference host and browser |
| Build | At most 60 seconds added processing for 10,000 variants, excluding dependency install and media transfer; at most 1 GiB additional peak memory |
| Runtime | At most 256 MiB additional memory for reference corpus; 32 concurrent queries per instance by default |
| Provider reads | Default deadline 2 seconds; total request deadline 5 seconds, including optional providers |

Publish limits and bounded host settings in the contract. Reject bad limits and excess input. Do not cut off instructions to meet a limit. Record hardware, corpus size, concurrent requests and how results were measured. A change to a target needs owner approval and evidence. Limit request rates and cancel work; do not let queues grow without bounds.

<a id="design-operational-requirements-readiness-and-recovery"></a>

#### Readiness and recovery

| State | Meaning |
|---|---|
| Disabled | Help is not selected. |
| Available | All selected required functions work. |
| Degraded | An optional provider or selected full-text feature fails; unaffected lookup and browse remain available. |
| Unavailable | The native corpus or a required trust check cannot be used. |

Show status for each function. Do not mark a missing required provider as healthy. Refuse protected requests when a required check fails, even if public help still works.

Help must not disrupt the task. A slow or failed provider gives a clear unavailable state. Cancel old work and ignore late replies. A missing topic leaves the source screen and its normal guidance intact. A search fault leaves browse and exact lookup working. A missing theme stops the GUI, not the core.

On startup, validate the selected settings, bindings, release and corpus before activation. Initialise only selected features. A failed required check blocks the affected operation; optional failures leave independent functions usable. On replacement activate the matching corpus as a whole. Rebuild from authoritative resources after failure and apply current suppression and access checks before restoring reads. Do not restore stale protected content. Keep per-instance work and memory within the declared limits; do not require distributed shared state. Horizontal instances use the same selected build and trusted policy. No cross-instance reading history or cached grants.

On shutdown, refuse new work, cancel outstanding reads and provider calls within declared deadlines, release readers, view registrations, streams and bounded caches, and drop late replies. Never claim a source action succeeded. No durable Help data needs restart replay or backup restoration. Provider recovery and authoritative publication remain with their owners.

<a id="design-operational-requirements-diagnostics-and-reporting"></a>

#### Diagnostics and reporting

Send safe, bounded codes, provider state and correlation to Logging when selected. A log failure cannot change a valid lookup. Use Logging's record severity levels below. These differ from Error Normalisation severity.

| Level | Use |
|---|---|
| debug | Routine technical detail |
| info | Corpus goes live or recovers |
| warn | Optional gaps or degraded providers |
| error | Bad required files, failed work or missing required providers |
| fatal | Confirmed severe security or availability incident only |

Limit repeated reports. Do not log normal no-match queries, raw queries or protected keys. Use Clock's public time contract when time is needed. Distinguish qualified time from missing time. Reporting may receive scoped total quality counts, not a personal click trail.

Help has no durable map commands, outbox or publication events. Do not copy Publisher's audit records. Use events or scheduled checks only for a justified provider link. Always trust current source reads over change notices.
Prevent recursive diagnostic submission or normalisation through a failed dependency. Keep required accountable evidence separate from Logging or Reporting results; [security](#design-security-privacy-and-evidence) owns mandatory evidence and access rules. Report missing provider coverage truthfully.

## 3. Public interfaces

The root `CONTRACT.md` belongs in the owning package and states separately what is implemented.

<a id="design-public-interfaces"></a>

### Public interfaces

**Summary:** Defines the intended transport-independent operations. Exact exported signatures belong in the root CONTRACT.md.

<a id="design-public-interfaces-primary-typed-service"></a>

#### Primary typed service

Expose a framework-independent TypeScript `HelpService` through composition. Bind trusted caller facts and scope on each call. Never keep one user's rights in a shared service. All reads return promises of typed results, including safe absence and failure states. Asset reads may return a bounded stream. The names below define the planned contract, not shipped APIs.
See [data model](#design-data-model-public-request-and-result-models) for shared types and [security](#design-security) for topic access and diagnostic permissions.

| Typed operation | Permission | Input → Output |
|---|---|---|
| resolveContext | Topic access | ContextQuery → ContextResult: exact, fallback or safe absence |
| listTopics | Topic access for each result | TopicQuery → Page of TopicSummary |
| getTopic | Topic access | TopicRequest → TopicView or safe absence |
| listCategories | Topic access for each result | CategoryQuery → Page of CategoryView |
| searchHelp | Topic access for each result; selected Search query contract ready | SearchQuery → SearchPage with match and completeness state, or explicit unavailable result |
| getGuide | Topic and step access | GuideRequest → GuideView or safe absence |
| getAsset | Topic and asset access | AssetRequest → permitted AssetContent or safe absence |
| getCoverage | help.coverage.read | CoverageQuery → CoveragePage with scoped gaps and counts |
| getStatus | help.status.read | StatusQuery → StatusView with scoped readiness and provider state |
| getAccess | Public or current IAM scope; no extra grant | AccessQuery → AccessView for permitted Help surfaces |

<a id="design-public-interfaces-other-public-interfaces"></a>

#### Other public interfaces

Build work, host composition and view state do not need remote calls. Native Help has no create, edit, delete or publish operations.

| Typed operation | Permission | Input → Output |
|---|---|---|
| composeHelp | Trusted host | CompositionInput → HelpService or readiness failure |
| compileResources | Trusted build or host | ResourceInventory and reader → checked corpus or findings |
| validateResources | Trusted build or host | ResourceInventory → bounded validation findings |
| registerContext / updateContext / releaseContext | Current view; no access grant | Context key, parent and scope → local state |
| resolveActiveContext / openHelp | Same topic access on read | Current or explicit key → Help view or safe absence |
| getIndexProjection | Approved Search registration and source access; independent of Search query readiness | Scoped request → permitted index fields and revision or withdrawal facts; supports independent data contribution, not mandatory reverse runtime invocation |
| getErrorDefinitions | Trusted source use | Version → Help error catalogue |
| getHelpDocumentType | Approved host composition | Version → reusable help document type |
| presentHelp | Same topic or diagnostic access | View configuration → shared Help components |

Source resource declarations remain public package data, not a remote registration command. The root CONTRACT.md must define exact exported types, signatures, bounds, stable error codes and compatibility rules. All interfaces share the same checks and core logic. Do not add host-specific API handlers.

<a id="design-public-interfaces-validation-paging-and-outcomes"></a>

#### Validation, paging and outcomes

A requested scope, area or language is a hint. Check it against trusted context. Check input and provider output shapes, identifiers, versions, language tags and the bounds in [operational requirements](#design-operational-requirements). Bind cursors to query, release and authorised scope. Use stable order and reject stale or mismatched cursors. Filter before ranking, counting and paging. An empty valid result is distinct from partial or failed work. An inaccessible resource is indistinguishable from an absent one where existence is protected. Recheck rights before disclosure. A result neither grants rights nor proves a business outcome.

For versioned resource schema and compatibility rules see [composition](#design-composition). For result certainty and errors see [error catalogue](#design-error-catalogue). For the HTTP mapping see [HTTP API](#design-http-api). No new business events, scheduled handlers, durable outbox, native import/export or private data access are required. The independently available Search projection is a bounded public contribution for selected discovery; the Search query port is required for that feature. The optional Publisher document type is a bounded public integration port. Source-owned data and approval remain with the source.

<a id="design-http-api"></a>

### HTTP API

**Summary:** Maps the public typed reads to optional HTTP routes. Domain rules remain in the typed service.

<a id="design-http-api-transport"></a>

#### Transport

The optional HTTP API uses the same service. Paths in the table are relative to `/api/help`. Help owns the routes, schemas, checks and adapters. The host may turn off HTTP when no remote or browser client needs it. The standard GUI needs a safe server read path for protected help. Do not expose the server corpus to the browser as a substitute for that path.

Encode stable IDs as single path segments; reject ambiguous encodings, traversal and malformed or duplicate query values. Use UTF-8, JSON for typed results and the approved media type for assets. Bind the trusted caller per request. Clients cannot supply identity, session, rights, installed release or tenant authority.

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| GET /context | `resolveContext` | context key, optional locale in query; typed JSON result | Topic access; shared status and error rules below |
| GET /topics | `listTopics` | filters, locale, page size and cursor in query; JSON page | Topic access for each result; no Search provider needed; shared status and error rules below |
| GET /topics/:id | `getTopic` | source-scoped ID as encoded path segment; optional section and locale in query; JSON topic | Topic access; shared status and error rules below |
| GET /categories | `listCategories` | parent, source, locale, page size and cursor in query; JSON page | Topic access for each result; shared status and error rules below |
| GET /search | `searchHelp` | bounded text, filters, locale, page size and cursor in query; JSON search page | Topic access for each result; shared status and error rules below |
| GET /guides/:id | `getGuide` | encoded guide ID; optional locale in query; JSON guide | Topic and step access; shared status and error rules below |
| GET /assets/:id | `getAsset` | encoded asset ID; topic or guide ID and locale in query; approved media bytes or bounded stream | Topic and asset access; shared status and error rules below |
| GET /coverage | `getCoverage` | scope hint, filters, page size and cursor in query; JSON coverage page | help.coverage.read; shared status and error rules below |
| GET /status | `getStatus` | scope hint and optional source in query; JSON status | help.status.read; shared status and error rules below |
| GET /access | `getAccess` | area and workspace scope hints in query; JSON access view | Public or current IAM scope; no extra grant; shared status and error rules below |

The [public interfaces](#design-public-interfaces) own each operation's inputs, output and meaning. The [security specification](#design-security) owns permissions. GET operations are read-only and repeatable, with no idempotency key or committed business effect; rate limits and mandatory evidence still apply. A retry may see a new source revision or access decision. Version the wire schemas with the public contract; do not silently alter a supported route or result meaning.

<a id="design-http-api-status-and-error-mapping"></a>

#### Status and error mapping

Use HTTP 200 for a valid read, including an empty list or a normal context miss; 400 for bad input; 401 for missing sign-in on a known protected operation; 403 for a denied known operation; 404 when a missing or denied resource must look the same; 409 for a disclosed version conflict; 429 for rate limits; 503 for an unavailable required provider; and 500 for an internal fault. Never use a status or body that reveals a hidden topic. Use Help's safe error codes and Error Normalisation's RFC 9457 formatter for error responses. Normal absence and approved fallback remain typed result states. The caller owns no new error handling rules.

<a id="design-http-api-transport-protection"></a>

#### Transport protection

Never put raw search text in logs, analytics or shared cache keys. Protect query strings at the host and proxy. Protected responses use private, no-store caching rules. Recheck rights before sending each result or asset. Do not serve protected material from a public cache, redirect, static export or pre-signed public link. Use applicable secure transport, headers, cookie and session controls under the Security Standard. Return safe Problem Details only for approved errors. Apply [error catalogue](#design-error-catalogue) and never expose hidden existence through status, length, metadata or redirects.

<a id="design-error-catalogue"></a>

### Error catalogue

**Summary:** Defines Help-owned errors and their controlled use with Error Normalisation.

Help owns the meaning of its errors. Use Error Normalisation with stable codes and message keys. Approve correction links at the source. Select the input code and supply the versioned catalogue, known outcome and separate disclosure choices. Do not pass raw errors for the library to interpret. Approve correlation, cause, field, correction key and message values independently. Keep private causes out of public views.

Use source namespace `help` and a versioned catalogue. The following code meanings and categories remain stable. The message key is the same stable name as the code. No raw exception, path, query, hidden topic ID or private cause is an approved public parameter. The initial public message keys need no parameter; an optional opaque support reference requires separate disclosure approval. Use the actual outcome and qualified retry rules from Error Normalisation.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| `help.invalid-request` | Invalid key, language or query / invalid | Rejected; no unchanged retry; correct request | `help.invalid-request`; safe field/correction only if approved |
| `help.invalid-resource` | Resource fails validation / invalid | Rejected or failed as known; correct declaration before retry | `help.invalid-resource`; restricted validation detail |
| `help.not-found` | No permitted result / not_found | Rejected or safe absence; browse permitted help | `help.not-found`; mask missing and denied alike |
| `help.incompatible` | No compatible topic / conflict | Rejected; use matching release | `help.incompatible`; show release facts only if permitted |
| `help.unavailable` | Required input or provider not ready / unavailable | Failed, timed out or unknown as known; conditional retry if safe | `help.unavailable`; do not expose private provider details |
| `help.limit-exceeded` | Declared limit exceeded / throttled | Rejected; narrow request or wait as applicable | `help.limit-exceeded`; safe limit/correction only |
| `help.internal` | Unexpected internal fault / internal | Failed or unknown as known; conditional or unknown retry | `help.internal`; safe support reference only if approved |

Normal absence and approved fallback are result states, not faults. Mask refused or withdrawn help as not found when details are private. Never show raw errors or private causes. Use approved translated words and checked message values. Retry advice does not grant rights.

For a denied known operation or missing authentication use the approved public refusal mapping and HTTP status without inventing a topic or revealing its existence. Use the generic Error Normalisation fallback if definition or disclosure checks fail. The actual read outcome determines certainty; a timeout or status never proves source state. Do not recursively normalise or log a fault from the same failing chain. Technical projections and diagnostic severity follow [operational requirements](#design-operational-requirements); message resources follow [internationalisation](#design-internationalisation).

## 4. Roles, permissions and data protection

<a id="design-security"></a>

### Security

**Summary:** Defines source-owned audience rules, IAM enforcement, confidentiality and privacy.

<a id="design-security-who-may-read-a-topic"></a>

#### Who may read a topic

The source declares who may read each topic and the risk of sharing it. Use the following audience rules. They are not a new set of IAM roles.

| Audience | Rule |
|---|---|
| Everyone | The source has approved the topic for public use. It has low security risk and needs no sign-in. |
| Signed-in users | The user has a valid session and the rights needed for the topic and its scope. |
| Staff or administrators | The user has the specific IAM permissions for the task, group or tenant. |
| Developers and operators | The user has the explicit developer or operator permission for the topic and its scope. A staff or admin role alone is not enough. |

A topic with no clear audience or risk decision must not be shown. Only low-risk, explicitly public topics may appear in the public area. A higher-risk topic must never be made public by a host override. Sign-in alone does not grant access to protected help. Developer help in the app is a source-approved resource in `help/`. Private developer notes in `docs/` do not enter Help. The same rules apply to titles, tags, links, media, translations and search data.

<a id="design-security-iam-and-app-context"></a>

#### IAM and app context

The active app area sets the upper limit on what Help may show. In a public area, show only low-risk help approved for everyone, even if the visitor has signed in. In a protected area, show public help plus the topics allowed by the current IAM decision and the source's area rules. A signed-in user may search all help they are allowed to read in that area, not just the topic for the current task. Do not let the current context grant rights or reveal a hidden feature.

On sign-in or a change of area, rebuild the permitted menu, search scope and current topic. On sign-out, expiry, loss of rights, tenant switch or an unknown IAM state, clear protected text, links, counts, results, history and cached views. Cancel outstanding reads. Recheck access before showing any new reply. If the open topic is no longer allowed, return to public help or a safe empty view. Do not name the hidden topic in that view.

Use current trusted IAM facts on the server before reading protected content or building search results. Follow source access rules and IAM decisions for every topic, including fallback links, translations, assets, print, deep links, suggestions and guided steps. The host may further restrict access, but cannot widen the source's rules. If IAM is absent or fails, serve only approved low-risk public help within the app area. Do not treat a failed check as an allow decision.
The host supplies trusted facts about the caller, session, tenant, site, app area, assurance, enabled features and installed release. Help uses the public IAM caller and access decision ports. Use IAM Integration when the host has composed it, or the equivalent public Authentication, Identity and Authorisation contracts through the host. Use the shared shapes in ADR-0012. Help does not own roles, grants, sign-in or session state. It never reads IAM stores.

For each protected topic, ask for the source-declared permission against the trusted resource and scope. Enforce the current decision and any assurance or recency rule. Do not infer access from a role name, a client flag, a route or a signed-in state. Unknown or denied rights fail closed. Public help does not need IAM, but must meet the public audience rule.

<a id="design-security-permission-catalogue"></a>

#### Permission catalogue

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| Topic access (source-declared) | Read, browse, search, guides and assets | Source topic, related resources, app area, current tenant/site | Explicit low-risk public rule or current IAM permission and scope; check each step, link and asset |
| `help.coverage.read` | Inspect coverage and quality | Permitted source, scope and fields | Authorisation; check required Audit evidence and source scope |
| `help.status.read` | Inspect readiness and provider state | Permitted operational scope | Authorisation; check source scope and mandatory evidence as applicable |

These are the Help identifiers. Authorisation's permission grammar is `resource:action`, so Help registers and checks them as `help.coverage:read` and `help.status:read`. The mapping is one-to-one and published in Help's contract; neither name widens the other.

Topic access means the source's public audience rule or its declared IAM permission for that topic and scope. It is not a new blanket read grant. Check guide steps and assets against their own rules as well. A list, count or search must not expose a topic the caller cannot read. Filter before ranking, counting and paging. Apply the same rules to direct calls and HTTP calls.

Help declares `help.coverage.read` for coverage and `help.status.read` for operational status. These grants do not give access to all sources or private topics. Check the relevant source scope and any mandatory Audit evidence before disclosure. Developer and operator topics still need their own source-declared IAM grants. The access view gives only the allowed Help surfaces and actions, not hidden topic IDs, raw policy or a copy of the user's roles. It does not grant rights to later reads.

<a id="design-security-trust-distribution-and-private-data"></a>

#### Trust, distribution and private data

<a id="design-security-public-and-private-files"></a>

##### Public and private files

Check how a file ships before checking how the app shows it. Public packages may contain only data approved for public release. This includes titles, keys, media and metadata. Hiding text in a server view does not hide it from someone who can get the package.

Ship truly private help through an approved private release channel or a protected resource provider set by the host. Keep private keys and hints out of public declarations. The source still owns the content, its history and its version rules.

Build a server-only corpus and approved private Search projection for private files. Search owns any selected full-text index; apply the same source disclosure, current access and withdrawal rules to all derived results. Keep them out of client bundles, static exports, source maps, public packages and public search. Refuse protected files if the host cannot keep them safe. A static public-only app cannot offer private help.

Check all requests and provider replies. Limit input and work. Give safe output and safe links. Use least privilege and server-side access checks. Keep private bodies, titles, keys, counts, media and indexes out of public bundles and source maps.

Check current rights before each read. Never trust a cached grant. Separate cached results by release, scope, language and access policy. Clear them on changes to any of these or to publication. Set time and size limits. Rebuild from the real source after a fault. Never restore stale protected help. Do not store private reading history or raw search terms.

Apply the [Security Standard](../../standards/security-standard.md), including ASVS 5.0 L2 and relevant L3 controls for sensitive operations. Treat browser inputs, package paths, manifests, provider replies, content, media and search projections as distinct trust boundaries. Require trusted session, principal standing, tenant and resource scope and applicable assurance; a group hierarchy, delegation or role label alone conveys no rights. Enforce current IAM decisions including revocation and explicit grants. Use provider-owned transport protection and reviewed platform primitives; do not add custom cryptography or key custody. Maintain proportionate threat modelling in the implementation repository. Any future application-level cryptography follows ADR-0020 and the Cryptographic contract.

<a id="design-security-privacy-and-evidence"></a>

#### Privacy and evidence

Use purpose-limited transient context and request facts. No personal clickstream, tracking, consent store or durable private reading history is required. Host feedback uses explicit consent where required. Apply the [Privacy Standard](../../standards/privacy-standard.md) to storage caused by Help. Respect source restrictions, correction, erasure and preservation; discard derived copies when access or source authority changes, without changing source records. No independent legal determination or publication authority is transferred to Help.

Host and source owners send evidence of their own accountable actions to Audit. Help sends evidence for privileged coverage reads and sensitive access refusals when the Security Standard requires it. Use trusted actor, scope, outcome, qualified time and correlation. Never send article bodies or raw queries. Use the Audit public intake. Tell accepted evidence apart from pending or failed delivery. Refuse a privileged action if required evidence cannot be supplied. Normal public reading is not audited.
Accountable actions must not disclose article text, raw queries or hidden resource identities to unauthorised parties. The responsible owner retains any mandatory evidence and holds. See [operational requirements](#design-operational-requirements-diagnostics-and-reporting) for diagnostic failure isolation.

## 5. Dependencies and composition

<a id="design-composition"></a>

### Composition

**Summary:** Defines public bindings, supported modes, resource discovery and dependency direction.

<a id="design-composition-operating-profiles"></a>

#### Operating profiles

| Profile | Required prerequisites | Safe absence |
|---|---|---|
| Disabled | None | No Help provider, routes, controls or resource processing |
| Headless native | Valid source inventory and safe corpus, Rich Text, Error Normalisation, trusted release and effective locale policy | No Nuxt, UI, Theme Manager, Publisher, Search or Localisation required |
| Graphical native | Headless prerequisites plus Nuxt, UI and effective Theme Manager contract | Missing graphical prerequisite disables the GUI; no unstyled mode |
| Protected | Selected native profile plus trusted caller, valid session, scope, assurance, current IAM access decisions and secure server delivery; Audit when required | Deny affected reads; only approved low-risk public help remains available |
| Supplementary | Selected native profile plus Publisher's current publication and access contract; protected prerequisites for restricted articles | Native help remains available, supplementary status is unavailable |
| Full-text discovery (including optional wider discovery) | Selected native profile plus approved Search query contract and independently available source contribution | Free-text discovery is unavailable; contextual lookup, exact retrieval and direct browsing remain available |

These modes can be used together. They are not separate services. Logging, Clock, Reporting and Localisation are optional. Supplementary authoring links to an independently mounted Content Editor workspace where selected. If a selected feature needs a port, it must fail safely when that port is missing.

<a id="design-composition-replaceable-parts"></a>

#### Replaceable parts

Keep the compiler, engine and Nuxt layer in one artefact. Give each a public entry point. The compiler reads the source files and makes a corpus in a common format. The engine reads that format through typed interfaces. It must not depend on a Nuxt database schema.

Keep file readers, content tools, search methods and the data layout private. They can change without breaking the contract. The public contract keeps stable keys, safe trees, revisions, access rules and result states. A safe tree is the checked form of text that UI can draw without raw HTML.

Give the file schema and public interfaces a version. Check and convert supported old schemas in the compiler. Reject unknown required versions with a clear error. New fields and topic types need stated defaults or a clear unsupported result. Never ignore new safety or access rules. Keep keys stable. A compatible upgrade must not need changes to the app's source code.

Use clear, bounded extension points for new providers and views. Test each on its own. Do not add a general plugin system or run code from help files. Keep provider adapters inside Help, not in the host.

Nuxt Content is a choice, not a rule. It may process files or adapt them to the corpus. It must pass the safe tree and private content checks. It must not set the engine's contract, data model or runtime needs. A different tool or a small custom tool is also valid. Nuxt i18n is a choice for app message assembly, not the Help core. Use TypeScript, the agreed toolchain and licence and supply chain checks. Do not add a second rich text renderer or require a hosted service.

Publish a complete root CONTRACT.md as the target contract before implementation and keep it current. Provide one composition operation and public TypeScript entry points. The core runs without Nuxt, browser APIs or Theme Manager. Use standard `app/`, `server/` and `shared/` source directories according to runtime responsibility, including the independent compiler and engine. Keep server-only readers and protected delivery in `server/`, browser-safe independent contracts and utilities in `shared/`, and client-specific state and views in `app/`. Follow the Capability Standard §3 without imposing Nuxt on the core. Meet the 50-line full composition ceiling in ADR-0012. Normal public calls count as use, not composition. The host chooses routes and may turn off the views. Help owns all reusable bindings, query code and controls. The host must not write Help adapters, maps or screens.

<a id="design-composition-contracts-and-contributions"></a>

#### Contracts and contributions

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| rich-text | safe content validation | Required — Native and supplementary formatted help | Refuse the affected core operation; cannot substitute an unsafe or missing provider. |
| ui | Shared controls and safe tree rendering | Optional — Required when GUI is enabled | Headless core remains available; standard GUI is disabled and cannot be accepted without this prerequisite. |
| theme-manager | Effective theme and semantic tokens | Optional — Required when GUI is enabled | Headless core remains available; standard GUI is disabled and cannot be accepted without this prerequisite. |
| authorisation | Current source-declared permissions, risk and scope for protected help | Optional — Protected help | Only approved low-risk public help; protected requests denied. |
| publisher | Independently managed supplementary help | Optional — Supplementary help | Native help remains available. |
| search | Authorised full-text query and candidate results | Required for selected full-text or wider discovery; optional for native lookup/browse | Refuse affected free-text queries when unavailable; native contextual lookup and browsing remain available. |
| error-normalisation | error definition validation and normalisation | Required — Help errors | Refuse the affected core operation; cannot substitute an unsafe or missing provider. |
| logging | Redacted operational diagnostics | Optional — Diagnostics | Lookup results remain unchanged; report diagnostic absence. |
| clock | Qualified operational time where needed | Optional — Timed operational signals | No qualified time claim. |
| reporting | Scoped aggregate quality reporting | Optional — Quality reporting | Coverage remains locally available. |
| Content Editor (host navigation) | Link to independently mounted generic editing of supplementary publications | Optional — Supplementary authoring | No editing link; Help remains read-only. No Help service call or dependency on Editor. |
| localisation | Optional source translation workflow | Optional — Translation coordination | Use approved bundled language variants. |
| audit | Accountable evidence for applicable privileged Help operations | Optional — Privileged operations requiring evidence | Refuse affected operations when evidence is mandatory; public help remains available. |
| authentication | Trusted session and assurance facts through host IAM ports | Optional — Protected help | Only approved low-risk public help. |
| identity | Trusted principal and tenant scope through host IAM ports | Optional — Protected help | Only approved low-risk public help. |
| iam-integration | caller-resolution and access-decision-port | Optional — Host-selected IAM composition | Use equivalent host-supplied public IAM contracts or public-only help. |

The host binds the documented public ports once and supplies trusted release, caller and area context, settings, effective locale, source inventory and permitted route placement. No host-specific adapter or private store access. When protected Help is enabled, current caller and access facts are mandatory for each protected operation. Required Audit evidence is mandatory when applicable. Optional provider failure never becomes an allow decision.

<a id="design-composition-finding-the-files"></a>

##### Finding the files

The Composition Standard owns the common file declaration rules. They define data, not a new package or service. Each source lists its files through its root public contract and public package exports or release manifest. Help owns the schema for help files and checks it. A source need not install Help or Nuxt Content.

The host selects the parts of the app and their releases once. Its build supplies that same list to Help. The Nuxt layer reads the public declarations of selected layers and independent packages. These packages need not contain a Nuxt layer.

Read each file from the exact package instance in use, even when linked or managed by a package manager. Do not search private code, the working folder or node_modules for guessed paths. Do not scan all dependencies. A dependency of a selected part may supply help only if the host selects its resource use through the public composition data. Count the same source and release once. Reject two active releases with the same source prefix unless an approved scheme keeps them apart.

The Nuxt adapter passes the list to the compiler. Other hosts pass their existing list once through the public TypeScript interface. The compiler reads files through a bounded reader. It does not use Nuxt's file rules. Stay inside declared roots. Reject path traversal, links that escape a root and undeclared network reads.

The host need not register each source or topic again. The same declaration rules work for help files and message files, either alone or together.

<a id="design-composition-dependency-direction-and-cycle-prevention"></a>

##### Dependency direction and cycle prevention

UI owns generic slots and lifecycle markers. A marker carries a stable context key. It carries no content, selector, permission or user data. Use the public UI marker, or the same neutral data contract in other hosts. Help installs its provider once. It draws the global toolbar button in the host slot and optional local Help controls through shared UI slots. With no provider the markers do nothing and no Help controls appear. The source screen still works.

UI never imports Help, finds topics or calls the Help server. Sources need not import Help. Logging's native help and context references are data contributions; the shared UI slot supplies the host-composed presentation binding, not a Logging-to-Help service dependency. Help uses Rich Text and Error Normalisation in the core. Its Nuxt layer uses UI and Theme Manager. No reverse dependency, shared private store, mandatory event bus, host adapter or per-screen host wiring is allowed.

A context interface registers a key with its parent and scope, updates it and releases it at the end. It can resolve the active context and offer an open-help action. Keep this state per view, not in a shared server singleton. Headless callers pass keys directly. Any new UI primitive must be part of UI's public contract and pass acceptance before use.
Logging's descriptor records information exchange for its help contribution; Help's descriptor retains optional diagnostic use of Logging. Under [FAC-10](../../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation), do not initialise either by requiring the other's GUI or diagnostics. The host composes Logging's independent diagnostic service before Help's optional diagnostic binding. Logging publishes native help resources and context keys as data and generic UI slots; the host places the Help-owned controls. Logging's core and screens do not call a Help engine or require it to initialise. The only service call in that pair is Help to the independent diagnostic port; never route a Logging diagnostic failure back through Help. Resource discovery, display and host placement are separate contributions, not reverse service invocations. If an actual published contract requires a reverse call or package edge, the selected mode cannot be accepted until the owning design/contract discrepancy is resolved. Do not remove a real dependency to conceal a cycle.

Publisher is optional for supplementary help. Search is required for the selected full-text or wider discovery feature; direct lookup and browse do not require it. Host composition registers eligible document types and independently available approved corpus contributions or snapshots. Help compilation and topic/context mapping initialise independently of Search readiness; Search ingests the selected approved generation before enabling free-text queries. Neither provider may initialise by invoking Help operations that require that provider. Assess any actual reverse read or callback contract under ADR-0016; use independent data contribution rather than a cyclic required service edge. Current source permission and publication are checked on use, not inferred from registration. The host may select a compatible IAM composition or its equivalent ports; no Help dependency on private IAM implementation. Content Editor and Localisation remain source or host workflows, not prerequisites for native lookup.

Validate the combined contract, package and Nuxt extension graph at G2–G4, including optional selected modes, startup, invocation and failure recursion. The conceptual graph alone is not proof. No mandatory store, queue, scheduler or infrastructure service is required by basic Help compilation, lookup and browse; Search retains its own selected-mode infrastructure requirements; protected delivery requires a safe server boundary and approved private resource channel. Any selected resource provider must be compatible and verified, not a fixture. Declare provider-independent infrastructure requirements only if actual implementation needs them.

<a id="design-composition-lifecycle-binding"></a>

#### Lifecycle binding

Use the [configuration](#design-configuration) and [operational requirements](#design-operational-requirements) for activation, readiness, recovery and stopping. Keep contribution declarations independent of Help and internationalisation. The host composes the global top-right entry and applicable contextual controls with trusted site, caller, selected release, locale and active context. Source and host must not implement Help's reusable viewer, mapping registry or access logic. Native help and routine message resolution do not require each other; interface messages are independently assembled from source catalogues under ADR-0011 and the Presentation Standard. Logging contributions do not require Help; ordinary Help operations do not require diagnostic delivery, while mandatory access and evidence guarantees remain binding. Do not add a universal manifest or runtime registry.

<a id="design-configuration"></a>

### Configuration

**Summary:** Defines Help-owned settings and host-supplied inputs without prescribing an implementation schema.

The following are conceptual setting identifiers. Help defines and validates its settings; the host selects values through the public composition contract. Configuration may manage approved host settings, but cannot reinterpret Help access rules. Effective values are scoped to the selected installation and, where allowed, tenant or view. No secret values or provider URLs belong here.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| enabled | boolean / false until selected | Installation | Host selects; no provider, routes or controls when off |
| presentationEnabled | boolean / false until selected | Installation; requires UI and Theme Manager | Host selects; core remains independent |
| httpEnabled | boolean / selected for clients needing HTTP | Installation; protected GUI needs safe server reads | Host selects validated transport; no public corpus bypass |
| protectedEnabled | boolean / false until selected | Installation/app area; trusted IAM and secure delivery required | Host selects; source and IAM rules cannot be weakened |
| supplementaryEnabled | boolean / false | Selected Publisher integration | Host selects; required publication port checked |
| fullTextSearchEnabled / widerDiscoveryEnabled | boolean / false until selected | Selected Search integration; wider discovery requires full-text mode | Host selects; require compatible Search query port and approved contribution readiness before affected search operations |
| selectedResources | inventory / required when enabled | Resolved release and public declarations | Host supplies; validate and activate matching corpus together |
| effectiveLocalePolicy | trusted policy / required | Supported locales and ordered approved fallback | Host resolves; source variants authoritative |
| routes / toolbarSlot | placement declaration / defaults in presentation | Host workspace and scope | Host selects; validate conflicts and disabled state |
| globalShortcut | optional key binding / none | View; cannot override OS/browser/assistive shortcuts | Host selects; Help validates |
| suppressionPolicy | trusted source/topic/variant restrictions / none | Host policy outside corpus; only narrows access | Authorised host; apply before reads; invalidate derived state |
| corpus / asset / metadata limits | bounded integers / operational defaults | Installation, applicable provider bounds | Help validates; no silent truncation |
| pageSize / query / link limits | bounded integers / operational defaults | Request and installation | Help validates and binds cursor to effective limits |
| concurrency / providerDeadlines | bounded integer/duration / operational defaults | Instance and request | Help validates; preserve total deadline |
| rate / cache bounds | finite positive limits and expiry / required effective values | Instance, scope and access policy | Help validates; refuse unbounded work and unsafe caching |
| optionalFeedback | approved host facility / absent | User consent where required | Host selects; no mandatory storage |

The authoritative numeric limits and targets are in [operational requirements](#design-operational-requirements). Host settings may choose tighter limits; revised acceptance targets need owner approval and evidence. Document concrete implementation defaults and ranges in root CONTRACT.md. Reject invalid, ambiguous, incompatible or missing required settings. No silent permission widening. Changes to source selection or schema require a matching validated rebuild; changes to locale, area, scope, suppression or access policy invalidate affected views and caches. Apply other changes only when the declared compatibility and activation rules permit them. Maintain an effective configuration revision with provenance; no durable settings store is owned by Help. Unknown or unsupported revisions fail safely, and a rollback cannot revive withdrawn content.

## 6. Presentation, help and internationalisation

Presentation is optional; Help still supports headless resource processing. Native help and message resources remain independent of GUI enablement.

<a id="design-presentation"></a>

### Presentation

**Summary:** Defines the uniform GUI, embedding, routes, screens and interaction. The core remains usable without the GUI.

Help has one look and feel across the app. A guide from Audit looks like a guide from Logging. The source supplies the words, facts and links. Help owns how people find, read and use them.

<a id="design-presentation-uniform-visual-design"></a>

#### Uniform visual design

Use the [Presentation Standard](../../standards/presentation-standard.md). Build the screens with UI Library controls and Theme Manager tokens. Use the same type, spacing, icons and states throughout Help. Do not make a second theme or a new set of controls. There is no unthemed mode.

Help owns the reading layout, the menus and all Help controls. A source must not ship its own Help templates, style sheets or rendering components. The host sets the brand, routes and place in the app shell. It does not build the Help screens.

Make the title, main task and next action clear at a glance. Keep reading widths and line spacing comfortable. Use space well, but do not crowd the page. Show the same meaning in light, dark and high-contrast modes. Do not rely on colour or icons alone.

<a id="design-presentation-global-and-contextual-help-access"></a>

#### Global and contextual Help access

Place one global Help button at the top right of the top navigation bar. Use the same position and appearance in public and signed-in areas. The host supplies the toolbar slot through the one composition operation. Help owns the button and its action. Keep it easy to reach at all supported widths.

Keep optional local Help controls beside fields, actions, sections and errors. These give direct access to the topic for that context. Sources declare context keys and use shared UI slots; Help supplies the controls. Give each control a clear accessible name. Do not rely on hover alone. A key shortcut may invoke the global action.

The global button opens the best permitted guide for the current context. A local control opens the guide for its own key. Both use the same Help Engine, access checks, panel and article renderer. If no global topic fits, open the permitted Help Centre. Omit local controls for topics that cannot be shown, without revealing why. Browse and the full-page view are available from within Help; show the search feature when selected and indicate unavailable Search readiness without preventing direct lookup. Approved article links and error correction references may also open a topic.

The global button stays in the same place as a user signs in or out. The set of allowed topics and local controls changes with the app area and current rights. With Help off, remove all Help controls and routes. Keep vital labels, task notes and error fixes in the source screen.

<a id="design-presentation-standard-views-and-layouts"></a>

#### Standard views and layouts

Use the following views in every host. The layout fits the space it has, not just the browser width. These are layout rules, not fixed pixel sizes.

| View | Layout and task |
|---|---|
| Help Centre | A clear page title and search box when full-text discovery is selected. A subject menu, getting started links and topic groups lead to the guides. Show only permitted content. |
| Search results | Show the query, scope and filters, then the ranked list. Each hit has a title, short extract, source and language when relevant. Provide page controls and a way to clear filters. |
| Article | Show the title, short summary, source, release and language. Place the body below these. Offer contents and section links, a back action and related guides. |
| Context panel | Open help beside the current task. Show a Help heading, close action, search box when full-text discovery is selected, topic path and article. Offer back and forward and a link to the full page. |
| Inline help | A short note or optional local disclosure beside a field or action. Use the shared Help renderer and link to the full guide. |
| Error help | An optional local Help control or approved link beside the safe error and immediate fix. Open the guide in the shared Help view. Do not read raw errors. |
| Guided help | Show the current step, progress, task note, target when present, back, next and exit. Offer the full text guide. |
| Coverage | A read-only workspace with source, release, language, gaps, broken links and provider state. Show summary counts and a filterable list. Link to the source or the permitted Publisher editor. |

The Help Centre builds its own menu and subject groups from the checked topic list. Use the source's approved labels and order. Do not ask the host to write a menu for each artefact. A topic path (breadcrumb) shows where the reader is and lets them go back to a group. Hide groups that have no permitted topics.

On wide views, place the subject menu beside the main reading area. Where useful, place the article contents beside the body. On small views, let the menu and contents fold away behind labelled controls. Do not hide any permitted task or link. The context panel may dock and resize on wide views. On small views it may become a dialog or a full page. Keep the source task in place.

Use a short disclosure for a simple note, a non-modal popover for brief help, a panel for more detail and a full page for long guides. Choose by content and space. The user can open the full article or close the view. Use Logging as the visual guide for the coverage workspace, but do not import its screens.

<a id="design-presentation-one-way-to-render-content"></a>

#### One way to render content

Use the same article renderer in the Centre, the panel and any other Help view. It reads the safe tree from Rich Text. UI draws the allowed parts. Help sets the page layout and adds its own controls. Never draw source Markdown as raw HTML. Do not run document code or allow source styles to change the layout.

| Content | Rule |
|---|---|
| Headings and text | Use a clear heading order and semantic text. Keep lines easy to read. |
| Lists and steps | Use real lists and show step order. Keep nested lists clear. |
| Tables | Use headers and labels. Reflow when possible; allow a labelled scroll area for wide data tables. |
| Code examples | Use safe, escaped text and preserve spacing. Never run examples. |
| Notes and tips | Use clear localised labels and shared styles. |
| Warnings and cautions | State the risk before the step. Use a clear label as well as any icon or colour. |
| Images and diagrams | Fit the available width. Show approved alt text and captions. |
| Audio and video | Use only allowed media or safe links. Give captions, transcripts and text versions where needed. Never autoplay. |
| Links and references | Use clear link text. Resolve topic IDs and section anchors. Mark links to outside sites and apply safe link rules. |
| Search extracts | Use safe text and mark matched words without changing their meaning. |
| Source and language | Show the owner and valid release. State the actual language, any fallback and any supplementary source. |

Use only parts allowed by the Rich Text profile. If the profile lacks a construct, use an allowed form or a safe link. A new rich-text construct needs approval under ADR-0011. Do not add a second parser or renderer to bypass the profile.

Give each section a stable anchor. Build the article contents from its permitted headings. Show related guides from approved links, not guessed links. Keep the same topic ID and anchors across views. A link to a protected topic is not proof of access; check access again when the user opens it.

Print the permitted article body with its title, source, release, actual language and useful links. Leave app menus and panel controls out of the print view. Use readable page breaks and contrast. Never reveal text that is hidden from the reader.

<a id="design-presentation-navigation-and-interaction"></a>

#### Navigation and interaction

Keep the topic, scroll target, search query and filters when the view changes. Keep back and forward history for the current Help session. When a reader goes back from a result, restore the search or browse state. Allow copying a stable permitted link with no private query data. Follow the [active context and pinned article rules](#design-functional-design-active-context).

Keep unsaved work in the app. Return focus to the control that opened Help when it closes, or to a safe nearby control if that one has gone. Non-modal views must not trap focus. Modal views use the shared accessible dialog rules. Keep the reading order clear. Provide keyboard and touch access to every action. Use accessible names and status announcements.

Search supports keyboard choice, cancellation and safe highlights. Return focus to the search box when the user clears it. Show loading, confirmed empty, partial, failed and unavailable states as distinct states. Show a way to retry or browse when allowed. Do not show hidden facts as part of an error or an empty state.

Support right-to-left text, long words, zoom, text size changes and reduced motion. Mark the true language and direction of each article. Do not persist panel or reading history by default. Clear protected views and state on sign-out, loss of rights or navigation. Help checks every protected read. The host keeps control of workspace access.

Guided help uses the steps and source-state rules in [functional design](#design-functional-design-guided-help). Coverage uses its [quality and feedback rules](#design-functional-design-quality-and-feedback). The GUI supplies no authoring or persistent mapping editor.

<a id="design-presentation-screen-definitions"></a>

#### Screen definitions

Full-page route placement remains configurable by the host. Defaults: Centre `/help`, search `/help/search`, article `/help/topics/:id`, guided full page `/help/guides/:id`, coverage `/admin/help/coverage`. Panels, inline and error help use shared slots, not independent routes. Local surfaces are embedded through shared Help components. The stable contexts and message namespaces identify Help's own resources, not new service operations. Common layout, interaction and [security requirements](#design-security) apply to every surface. Default paths below are host-overridable. Embedded views use Help's public components.

<a id="design-presentation-help-centre"></a>

##### Help Centre

| Aspect | Requirement |
|---|---|
| Purpose | Browse available guidance |
| Presentation | Full page with generated permitted subject menu and search |
| Interaction and behaviour | Browse categories, open topics, search |
| Public operations | listCategories, listTopics, getTopic, searchHelp, getAccess |
| Permissions | Topic access; public or current permitted area |
| Help resources | [`help.centre`](#design-help-native-contexts) |
| Internationalisation resources | [`help.centre.*`](#design-internationalisation-message-families) |

<a id="design-presentation-search-results"></a>

##### Search results

| Aspect | Requirement |
|---|---|
| Purpose | Find permitted guides |
| Presentation | Ranked results, scope, filters, completeness and paging |
| Interaction and behaviour | Search, clear filters, cancel, open result and restore query |
| Public operations | searchHelp, getTopic |
| Permissions | Topic access for every hit and suggestion |
| Help resources | [`help.search`](#design-help-native-contexts) |
| Internationalisation resources | [`help.search.*`](#design-internationalisation-message-families) |

<a id="design-presentation-article"></a>

##### Article

| Aspect | Requirement |
|---|---|
| Purpose | Read a compatible guide |
| Presentation | Safe article, provenance, language, contents and related links |
| Interaction and behaviour | Navigate headings and links, copy permitted link, print |
| Public operations | getTopic, getAsset |
| Permissions | Topic and asset access |
| Help resources | [`help.article`](#design-help-native-contexts) |
| Internationalisation resources | [`help.article.*`](#design-internationalisation-message-families) |

<a id="design-presentation-context-panel"></a>

##### Context panel

| Aspect | Requirement |
|---|---|
| Purpose | Get guidance without leaving a task |
| Presentation | Embedded panel, topic path, article, search and close controls |
| Interaction and behaviour | Follow active context or pin article; resize, navigate and close |
| Public operations | resolveContext, getTopic, getAsset, searchHelp |
| Permissions | Topic and asset access |
| Help resources | [`help.context`](#design-help-native-contexts) |
| Internationalisation resources | [`help.context.*`](#design-internationalisation-message-families) |

<a id="design-presentation-inline-help"></a>

##### Inline help

| Aspect | Requirement |
|---|---|
| Purpose | Understand a field or action |
| Presentation | Shared embedded short note or disclosure |
| Interaction and behaviour | Open declared context or full guide |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | [`help.inline`](#design-help-native-contexts) |
| Internationalisation resources | [`help.inline.*`](#design-internationalisation-message-families) |

<a id="design-presentation-error-help"></a>

##### Error help

| Aspect | Requirement |
|---|---|
| Purpose | Find approved correction guidance |
| Presentation | Local control beside safe error and immediate fix |
| Interaction and behaviour | Open approved context or link without reading raw errors |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | [`help.error`](#design-help-native-contexts) |
| Internationalisation resources | [`help.error.*`](#design-internationalisation-message-families) |

<a id="design-presentation-guided-help"></a>

##### Guided help

| Aspect | Requirement |
|---|---|
| Purpose | Follow user-controlled steps |
| Presentation | Step, progress, approved target, text alternative and exit |
| Interaction and behaviour | Start, pause, resume, back, next and exit; no business actions |
| Public operations | getGuide, getTopic, getAsset |
| Permissions | Topic, step and asset access |
| Help resources | [`help.guide`](#design-help-native-contexts) |
| Internationalisation resources | [`help.guide.*`](#design-internationalisation-message-families) |

<a id="design-presentation-coverage"></a>

##### Coverage

| Aspect | Requirement |
|---|---|
| Purpose | Inspect authorised resource quality |
| Presentation | Read-only workspace with scoped counts, gaps and provider state |
| Interaction and behaviour | Filter, page, inspect and open permitted source/editor links |
| Public operations | getCoverage, getStatus |
| Permissions | help.coverage.read; help.status.read for status; source scope and mandatory Audit evidence |
| Help resources | [`help.coverage`](#design-help-native-contexts) |
| Internationalisation resources | [`help.coverage.*`](#design-internationalisation-message-families) |

<a id="design-help"></a>

### Native help

**Summary:** Defines the native help that Help itself supplies. Actual content remains in its owning repository.

<a id="design-help-ownership-and-contribution"></a>

#### Ownership and contribution

Help supplies native user guidance in root `help/` under ADR-0011 and the Capability Standard §3. Developer and maintainer notes stay in root `docs/`. Help resolves its own topics through the same engine and access checks, without recursive opening or a second provider. Essential labels and corrections remain usable without topic resolution. The source resource model is in [data model](#design-data-model); source coverage and checks are in [functional design](#design-functional-design).

Provide a complete initial `en-GB` help set for all applicable screens, actions and workflows. Additional approved BCP 47 variants use the same stable topic and context identities and record the reviewed source revision. Use compatible release metadata, safe content and the public declaration convention in [composition](#design-composition). Do not register each resource in the host. Public help must be approved low-risk; protected guidance needs current topic and source scope. Private developer notes do not enter Help.

<a id="design-help-native-contexts"></a>

#### Native contexts

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| `help.centre` | Permitted Help users | Getting started, browse and navigation | Initial en-GB, approved variants, same source key |
| `help.search` | Permitted Help users | Queries, filters, results and incomplete search | Same |
| `help.article` | Permitted Help users | Reading, language, provenance and links | Same |
| `help.context` | Permitted Help users | Context selection, pinned views and closing | Same |
| `help.inline` | Permitted Help users | Local guidance and full guide links | Same |
| `help.error` | Permitted Help users | Error guidance and safe correction links | Same |
| `help.guide` | Topic and step access | Guided steps, progress, conditions and fallback | Same |
| `help.coverage` | `help.coverage.read`; `help.status.read` for status; scoped access | Coverage, gaps, status and filters | Same; protected distribution where required |

Declare stable subordinate field, action and error keys for each applicable view; use the error catalogue's stable codes as the source-owned error context references or explicitly mapped stable keys. Include language and access changes, failure and recovery, and the limits of available guidance. Cover supported headless consumption where user-facing guidance applies. Use plain language, source factual review and the topic and media rules in the functional design. Do not publish sensitive implementation detail to public audiences.

<a id="design-internationalisation"></a>

### Internationalisation

**Summary:** Defines Help-owned interface messages, keys, parameters and contribution independently of native help.

<a id="design-internationalisation-ownership-and-locale"></a>

#### Ownership and locale

App composition owns the choice and assembly of message files. Its reusable framework integration finds and checks the files. The chosen i18n tool joins them and formats messages. The host sets locale and override rules. Sources own their words. Localisation can help translate them, then hands the results back to the source for approval.

Help owns only its own screen messages. It does not join message files for other artefacts. UI, Configuration, Profile and Localisation do not own this task either. No new service is needed. Neither Help nor Localisation is needed to show approved text in more than one language. Hosts must not write their own message merging code.

Publish a complete initial `en-GB` message catalogue in root `i18n/`; support additional approved BCP 47 variants without changing code. Apply ADR-0011 and the [Presentation Standard](../../standards/presentation-standard.md). Do not hard-code user-facing interface wording in domain logic or Vue views. Use approved deterministic host fallback, actual language and direction, text expansion, pluralisation and locale-aware formatting through the standard locale facilities. No runtime translation service is required. Use Clock for applicable time semantics.

<a id="design-internationalisation-message-families"></a>

#### Message families

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| `help.centre.*` | Centre headings, menu, getting started and browse controls | Named safe text labels if needed | en-GB complete; approved variants |
| `help.search.*` | Search, filters, paging, loading, empty, partial, failure and announcements | Bounded non-negative permitted counts, safe labels | Format numbers/plurals by locale; no raw private query |
| `help.article.*` | Contents, related links, release, language, print, copy and fallback | Approved release and language labels, safe source label | Actual language and direction |
| `help.context.*` | Global/local Help, panel, follow/pin, resize and close | Safe permitted context label | Accessible names and status |
| `help.inline.*` | Inline disclosure and full guide links | Safe field or action label | Accessible wording |
| `help.error.*` | Error help controls and correction references | Approved safe correction labels only | No raw cause |
| `help.guide.*` | Step, progress, start, pause, resume, back, next, exit and text alternative | Positive step number and count; safe approved labels | Locale-aware numbers and accessible announcements |
| `help.coverage.*` | Scoped findings, filters, readiness, status and provider state | Permitted counts, locale, safe release/source labels | Scope and completeness clear |
| Exact error keys in [error catalogue](#design-error-catalogue) | Safe error wording and applicable approved correction references | Only parameters approved in that catalogue | Do not infer retry or permission from wording |

Each family covers all applicable labels, headings, instructions, actions, placeholders, controls, loading/empty/partial/stale/unavailable/error states, hints and accessible names or announcements in its screen definition. Publish a stable, complete key inventory in the public contract with the first implemented release; reject missing or ambiguous keys in development. Use only declared named typed parameters, escape text, validate values and preserve plural and parameter semantics. Do not join translated sentence fragments or pass hidden resource facts. Host overrides may change wording, not source instruction authority, access or parameter contracts. Validate overrides and namespace uniqueness during public resource composition. Native topic translation and interface messages are separate; use [help](#design-help) for native content.

## 7. Acceptance criteria

These conditions apply under the [development protocol](../../../CONTRIBUTING.md#four-acceptance-gates). The specification and [descriptor](artefact.json) define intended behaviour, not implementation or verification status.

<a id="design-acceptance-criteria"></a>

### Acceptance criteria

**Summary:** Defines observable G2 implementation, G3 independent acceptance and G4 host integration conditions. No execution results are recorded here.

Follow the [four acceptance gates](../../../CONTRIBUTING.md#four-acceptance-gates). Every applicable requirement in the specification set must be implemented and covered by proportionate verification. Optional features need enabled and absent modes.

<a id="design-acceptance-criteria-g2--implementation-completion"></a>

#### G2 — Implementation completion

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Functional, model and lifecycle requirements | Complete compiler, headless engine, all supported reads, guided assistance, safe failures, invalidation and lifecycle; no placeholder behaviour |
| Public contract and HTTP | Root CONTRACT.md independently sufficient; exported types, resource declarations, routes, errors, permission IDs, schemas and compatibility agree with specification and package metadata |
| Configuration and providers | Validated settings, required/optional ports, resource declarations and supported modes; prepared real-provider and negative-path verification |
| Security and data | Server IAM checks, private distribution, protected caches, safe trees, threat controls, evidence and applicable storage register |
| GUI, help and messages | Every screen, control and embedding facility works through owned reusable code; complete initial native help and messages; verification prepared |
| Independent verification preparation | Requirement-to-evidence mapping, independent consumer and Nuxt minimal host, applicable real providers, functional, security, performance and visual checks prepared; actual dependency declarations available |

<a id="design-acceptance-criteria-g3--independent-artefact-acceptance"></a>

#### G3 — Independent artefact acceptance

| Outcome | Acceptance condition |
|---|---|
| Resource ownership | A Nuxt layer, an independent TypeScript package and host help combine through the same public declaration without reverse dependencies; two independently packaged sources and host help combine without copies, manual topic registration or cross-source namespace replacement. Developer files and unrelated packages never enter the corpus. |
| Build validation | Invalid metadata, unsafe markup, duplicate keys, path escapes, bad links, cyclic fallback and missing required resources fail safely. Valid optional absence is reported. |
| Release compatibility | A compatible upgrade changes the corpus with no consumer source edits; rollback matches the application release. Old and incompatible topics never silently resolve. |
| Context and language | Exact and approved fallback, direct links, aliases, missing contexts, stale translations and locale changes behave as specified. |
| Discovery | Exact/context lookup and navigation operate without Publisher or Search. Selected full-text discovery uses a real compatible Search provider and independently available approved contribution; verify relevance, synonyms, spelling tolerance, scope, safe suggestions and pagination. Search failure disables affected free-text retrieval, not native browse or direct lookup. No duplicate Help full-text index or reverse required callback. |
| Security | Public area exposes only approved low-risk help. Signed-in protected areas enforce current IAM rights, including explicit developer and operator permissions. Public package inspection excludes confidential resources; private source delivery and public-only static mode fail safely. Public bundle inspection and real protected reads prove tenant isolation, no hidden result metadata, current access checks and safe withdrawal; test direct links, caches, session expiry and revocation. |
| Presentation | Meet the visual and interaction acceptance conditions below. Use the same renderer, generated menus and controls for all sources. Prove the host needs no Help-specific screens or adapters. |
| Active context | The global toolbar button resolves the last valid source context. Local controls resolve their declared keys. Check focus, navigation and removal. All Help controls vanish without Help. Stale responses never reopen a view. |
| Content quality | Required topic structures, minimum coverage, translated revision checks, assets, orphan and broken references are checked; optional feedback has no mandatory storage. |
| Guided and error help | No automatic business action; missing targets recover to text or stop; normal error guidance remains usable without Help. |
| Operations | Diagnostic failure is isolated, coverage and readiness are accurate, sensitive content is not logged, required Audit evidence is handled safely and numeric limits hold for representative load. |
| Specialisation and lifecycle | Approved host extensions retain provenance; unauthorised overrides fail; emergency suppression survives fallback and rollback; source patch releases replace the corpus atomically. |
| Replaceability | Supported old schemas convert safely, unsupported safety fields fail closed, and an alternative processor supplies the same engine without framework dependencies. |
| API parity | Direct typed and HTTP reads return the same permitted data and safe outcomes. Check all routes, protected assets, permission scope, pagination, limits and private response caching. Disable HTTP without breaking headless use. |
| Independent integration | Public contract alone supports headless and Nuxt consumers; the full composition fits 50 lines. Independent acceptance precedes actual application integration and owner visual approval. |

Prove the core builds and runs with no Nuxt installed. Check compilation, lookup and protected reads independently; verify selected search with the real Search contract and approved corpus contribution. Prove the Nuxt layer apart. Check that packages supply files on their own and that the app stays within its composition budget. Check the safe trees, private files, and compatible upgrades. Choose a content tool only when it passes these checks. Integrated visual approval belongs to G4.

Also verify schema and settings validation, exact error catalogue/disclosure mapping, absence of mandatory provider and safe fallback for optional provider failure, bounded shutdown and recovery, current policy after rollback, complete native help and message resources, approved overrides and language fallback. Verify enabled HTTP and disabled HTTP modes, protected assets and real IAM decisions, applicable Audit evidence and Logging diagnostics through public contracts. Demonstrate that no reciprocal service/package/extension cycle exists for any selected mode.

<a id="design-acceptance-criteria-g3--visual-and-interaction-acceptance"></a>

#### G3 — Visual and interaction acceptance

Use at least two independently composed source artefacts and host help. Include the same kinds of content from each source. Prove that one renderer draws them in the same way without source templates or host adapters.

Check all the standard views at the widths set by the Presentation Standard, on desktop, tablet and mobile. Check light, dark and high contrast. Check keyboard, touch, zoom, screen reader use, reduced motion, long translations and right-to-left text. Verify WCAG 2.2 AA and criterion 3.3.5. A visual review alone does not prove access or safety.

Check one global Help button at the top right in public and signed-in areas. Check local field, action, section and error controls open the correct permitted topic through the same Help System. Check context capture before toolbar focus moves, generated menus, search, focus, back and forward, copied links and print. Resize an open panel and keep the topic and source task. Change context and language and ensure old replies do not reopen the view. Check the user can finish or leave guided help without the app doing the task for them. Check no Help control or route remains when Help is off. Check loss of access clears protected text, links and state. Test a visitor, signed-in user, staff member, admin, developer and operator using distinct IAM grants. Test both app areas, tenant switches, expiry, revoked rights, assurance changes and IAM outages. A public view must never show protected or higher-risk help, even for a signed-in developer. Search, counts, direct links, assets and late replies must not leak hidden topics.

Obtain owner visual approval of the independently composed Help interface. Integrated acceptance follows G3. No new host-specific Help screen or adapter may be used to pass acceptance.

<a id="design-acceptance-criteria-g4--integrated-application-acceptance"></a>

#### G4 — Integrated application acceptance

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Composition | Integrate the independently accepted artefact into the application test template through its root CONTRACT.md alone and accepted provider revisions. Count all applicable composition wiring within the 50-line ceiling. |
| Real source journeys | Use at least two composed source artefacts and host help; resolve global and local contexts and render approved resources with real source, IAM, applicable Audit/Logging and selected optional provider contracts. Verify no host-owned Help logic. |
| Integrated protection and failure | Exercise public/protected navigation, direct URL, refresh, restored tabs, session expiry, revoked access, tenant change, provider failure, withdrawal and recovery. Confirm no protected data leak. |
| Uniform user experience | Repeat applicable visual and interaction acceptance in the actual host; verify source work, layout, theme, accessibility, locale and context behaviour. Obtain owner visual approval. |
| Upgrade and absence | Verify independent compatible source and Help upgrades, disabling optional modes and Help itself, with source functionality intact; validate selected combined contract, package and extension graph. |

No G1 design approval proves implementation or actual acceptance. No G2 result substitutes for G3, and no isolated acceptance substitutes for G4.
