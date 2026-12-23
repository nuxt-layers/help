# Help consumer contract

> **In short:** one framework-independent TypeScript service that finds, checks and delivers each source's own help for the current release, language, app area and rights, with an optional Nuxt layer for the screens and an optional HTTP API.

| Item | Status |
|---|---|
| Contract | `1.0.0-target`: a target contract stating intended public behaviour |
| Implementation | None: no package code exists |
| Release | None |
| Verification | None: no behaviour has been verified |
| Capability compatibility | `Help` 1 (declared, not yet provided) |
| Graphical mode, full-text search, supplementary help | Specified, but each cannot be activated until its gaps in [Open reconciliation](#open-reconciliation) are closed |

Everything a consumer needs is in this document: how to contribute help, how to compose the service, what to supply, what it guarantees, how it fails and what a test double must reproduce. The words *must*, *never* and *only* are requirements on an implementation or, where stated, on a consumer.

## Contents

[Purpose](#purpose-and-boundaries) · [Contribute help](#contribute-help) · [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Rules](#rules-and-lifecycle) · [Errors](#errors) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [Provided to and consumed from others](#provided-to-and-consumed-from-others) · [Test doubles](#test-doubles) · [Verification](#verification) · [Compatibility](#compatibility) · [You will hit this](#you-will-hit-this) · [Open reconciliation](#open-reconciliation)

## Purpose and boundaries

Help owns: checks on help files; the derived corpus, registry and topic and context mappings; context resolution; topic retrieval, browsing and guides; safe delivery of topics and assets; coverage and readiness; the reusable Help screens and controls; and its own native help and interface messages.

It does **not** own, and never decides: the words, instructions, translations or context keys of another source; publication, revisions or withdrawal of managed articles (Publisher); editing (Content Editor); full-text indexing or ranking (Search); identity, sessions, roles or grants; settings storage or locale preference; diagnostics storage, evidence custody or reports.

- Help has no database, migrations, events, outbox, scheduled tasks or message queue. Everything it holds is derived and rebuildable from the sources of the installed release.
- Reading help never proves that a task succeeded, and never grants a right.
- Help never writes to a source, edits installed files, renders raw HTML, runs code from content or fetches an undeclared remote file.
- A source works without Help. Lookup, browse and guides work without Publisher or Search.

## Contribute help

A source (an artefact or the host app) contributes help as data. It needs no dependency on Help and no code.

```
help/
  manifest.json
  en-GB/...        Markdown topic bodies
  assets/...       approved images and other files
```

A package exposes it with the package export `"./help/*": "./help/*"`, lists the files in its `files`, and declares it in `package.json`. Developer notes stay in `docs/` and are never read; interface messages stay in `i18n/`.

### The declaration

Each contribution is a *resource contribution envelope* (*Composition standard* in [RESOURCES.md](RESOURCES.md), public resource contributions), an entry of the `resources` array in `package.json`:

```ts
type ResourceDeclaration = {
  type: 'native-help'
  namespace: SourceName         // must equal the manifest's source
  schemaVersion: 1              // of the manifest
  release: string               // the source's own release label
  location: string              // './help/', relative to the package
  locales: Locale[]
  access: 'public' | 'protected'
}
type ResourceContributionRef =
  | { kind: 'package'; name: string }                       // reads the installed package's declaration and version
  | { kind: 'directory'; path: string; declaration: ResourceDeclaration; installedRelease: ReleaseVersion }   // a host's or test's own
  | { kind: 'provider'; ref: string; declaration: ResourceDeclaration; installedRelease: ReleaseVersion }     // read through ResourceReader
```

Other resource types in `resources` are ignored. `appliesTo` is matched against the installed package version, or `installedRelease`, never against `release`.

`access: 'public'` states that every file at the location is approved for public distribution. A protected topic must never be in a `public` contribution: compilation fails.

A declaration whose location has no `manifest.json` is left out of the corpus with the optional finding `missing-manifest`; it never fails a build. Topic files with front matter but no manifest, as some sources publish today, therefore stay valid files that Help does not yet show.

### Names, keys and revisions

| Value | Rule |
|---|---|
| `SourceName` | `^[a-z][a-z0-9-]{0,39}$`; unique in one composition. `help` is Help's own; the host app uses a name of its choice, such as `app` |
| Key (context, topic, category, asset, guide) | `<source>.<segment>(.<segment>)*`, segments `[a-z0-9-]+`, at most 96 characters. The first segment is the source name. A retired key is never reused |
| Step and anchor ID | `^[a-z][a-z0-9-]{0,63}$`, unique within its guide or topic |
| `revision` | An opaque source token of at most 64 characters, compared only for equality |
| Locale | A well-formed BCP 47 tag in canonical case |
| `appliesTo` | A SemVer range over the source's own release. Absent means every release |

### Manifest

`help/manifest.json` is strict JSON: an unknown property, or an unknown value of an access, audience, risk, area, kind or type field, fails the build. `ManifestSchema` is exported from the package root.

```ts
type HelpManifest = {
  schemaVersion: 1
  source: SourceName
  defaultLocale: Locale
  locales: Locale[]                 // includes defaultLocale
  categories?: Category[]
  contexts?: ContextDeclaration[]
  topics?: Topic[]
  assets?: Asset[]
  guides?: Guide[]
  extensionPoints?: ExtensionPoint[]
  extensions?: ExtensionUse[]
}

type AccessIntent =
  | { audience: 'everyone'; risk: 'low'; area: 'public' }
  | { audience: 'signed-in' | 'staff' | 'developer'
      risk: 'low' | 'elevated' | 'high'
      area: 'protected'
      permission: string            // the source's own IAM permission, passed to decide unchanged
      resourceScope: string         // a source-declared scope kind, passed to decide
      assurance?: { level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number } }

type Category = { id: Key; parent?: Key; order: number; labels: Record<Locale, string> }

type ContextDeclaration = {
  id: Key
  kind: 'app' | 'artefact' | 'workspace' | 'screen' | 'section' | 'field' | 'action' | 'error' | 'task'
  parent?: Key                      // explicit; never inferred from dots
  meaning: string
  feature: string                   // shown only while the host says the feature is enabled
  appliesTo?: ReleaseRange
  access: AccessIntent
  primaryTopic?: Key
  fallbackTopics?: Key[]            // ordered
  aliases?: Key[]                   // old context keys that still resolve here
  required: boolean
  notNeededReason?: string          // required when required is false and there is no primaryTopic
}

type Topic = {
  id: Key
  type: 'concept' | 'task' | 'reference' | 'troubleshooting' | 'tutorial' | 'glossary'
  access: AccessIntent              // one decision for every variant
  categoryIds?: Key[]
  relatedTopicIds?: Key[]           // at most 32
  keywords?: string[]
  synonyms?: string[]
  variants: TopicVariant[]
}

type TopicVariant = {
  locale: Locale
  title: string                     // 1 to 200 characters
  summary: string                   // 1 to 500 characters
  body: string                      // path under help/, to a Markdown file
  revision: Revision
  appliesTo?: ReleaseRange
  reviewedSourceRevision?: Revision // required on every variant other than the default locale
}

type Asset = {
  id: Key
  files: { locale: Locale | 'neutral'; path: string; mediaType: MediaType; size: number; revision: Revision
           alt?: string; decorative?: true; caption?: string; transcript?: Key | string
           reviewedSourceRevision?: Revision }[]
  access: AccessIntent              // never wider than any topic or guide that uses it
}

type Guide = {
  id: Key
  access: AccessIntent
  variants: { locale: Locale; title: string; revision: Revision; appliesTo?: ReleaseRange
              reviewedSourceRevision?: Revision; prerequisites: string; textAlternative: Key
              steps: GuideStep[] }[]
}
type GuideStep = {
  id: StepId
  instruction: string               // inline Rich Text
  anchor?: Key                      // a context key the source marks on screen
  condition?: StateFact             // skip only when this is known to be false
  expectedState?: StateFact         // the next step waits for this
  waitLimitSeconds?: number         // 1 to 600; required with expectedState
  links?: Key[]
  access?: AccessIntent             // in addition to the guide's
}
type StateFact = { fact: Key; equals: string | number | boolean }

type ExtensionPoint = { id: Key; allows: ('related-link' | 'category' | 'label')[] }
type ExtensionUse = { point: Key; topicIds?: Key[]; categoryIds?: Key[]; labels?: Record<Locale, string> }
```

`MediaType` is one of `image/png`, `image/jpeg`, `image/webp`, `image/gif`, `video/mp4`, `audio/mpeg`, `audio/mp4`, `application/pdf` and `text/vtt`. The file's content must match. SVG and HTML are refused. Video and audio never autoplay and need a caption or transcript; any other media is linked, not embedded.

### Topic bodies

A body is UTF-8 Markdown of at most 256 KiB in the Rich Text `document` profile, checked with `@nuxt-layers/rich-text`. Raw HTML, unsafe links and images without alt text fail the build.

| To link to | Write | Becomes |
|---|---|---|
| Another topic | `[text](/help/topics/<topic key>)`, optionally `#<anchor>` | A topic link, resolved and access-checked by Help, on whatever route the host uses |
| A section of this topic | `[text](/help/topics/<this key>#<anchor>)` | An anchor link |
| An asset | `![alt](asset:<asset key>)` | An image Help serves through `getAsset` |
| Outside | An `https:` or `mailto:` address | A link marked as leaving the app |

`doc:` links are not accepted in help. Each heading gets an anchor: the heading's plain text in NFKC, lower case, runs of characters that are not letters or digits replaced by `-`, ends trimmed, cut to 64 characters, with `-2`, `-3` and so on for repeats. Anchors are part of the source's public keys: renaming a linked heading breaks the link and fails the build.

### Required content

Every source that contributes help supplies an overview topic, a getting-started topic, a topic for each supported user task, help for fields, actions and errors that are not clear without it, and a context entry for each thing that needs help, including tasks that need special rights. Each context with `required: true` must have an approved topic in the default locale. Task, troubleshooting and other topic types carry the content their type calls for; the source checks that steps are true for the release, which no build can prove.

## Install

| Entry | Holds |
|---|---|
| `@nuxt-layers/help` | `composeHelp`, `createContextScope`, all public types, `ManifestSchema`, `helpErrorCatalogue`, `helpPermissions`, `helpSettingDefaults`. Framework independent and browser safe except `composeHelp` |
| `@nuxt-layers/help/compiler` | `compileResources`, `validateResources`. Framework independent; needs Node |
| `@nuxt-layers/help/nuxt` | Optional Nuxt layer: HTTP routes, screens, components, help and message resources |
| `@nuxt-layers/help/nuxt/server` | `provideHelp`, the Nuxt composition call |
| `@nuxt-layers/help/testing` | Test substitutes for host ports; refused outside tests |

Nothing else is importable.

```bash
pnpm add github:nuxt-layers/help
```

Framework-independent composition:

```ts
import { composeHelp } from '@nuxt-layers/help'
import { compileResources } from '@nuxt-layers/help/compiler'

const compiled = await compileResources(inventory)          // at build or start-up
const composed = await composeHelp({ corpus: compiled.corpus, settings, resolveContext })
const help = composed.service                                // HelpService
```

Nuxt composition:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/theme-manager', '@nuxt-layers/ui', '@nuxt-layers/help/nuxt'],
  help: { selectedResources: [{ kind: 'package', name: '@nuxt-layers/attendance' }] },
})

// server/plugins/help.ts
export default defineNitroPlugin(() => {
  provideHelp({ resolveContext })          // add decide, publisher, search, audit, logging as the mode needs
})
```

The layer compiles the selected resources during the Nuxt build and fails the build on any required fault. Each `selectedResources` entry is a `ResourceContributionRef`; a package's release comes from the installed package, never from a setting. The host's whole Help-specific composition must not exceed 50 lines; `examples/minimal-host` must show it. A host writes no Help adapter, query, mapping or screen.

## Settings

The host passes `HelpSettings` to `composeHelp` or `runtimeConfig.help`; in Nuxt, `help.selectedResources` in `nuxt.config.ts` names the inventory. Unknown, out-of-range or inconsistent values make composition fail; there is no silent fallback.

| Setting | Default | Meaning and range |
|---|---|---|
| `enabled` | `false` | `false`: no provider, routes, controls or resource processing |
| `presentationEnabled` | `false` | The screens; needs UI and Theme Manager |
| `httpEnabled` | `true` in Nuxt, else `false` | The `/api/help` routes. Protected GUI reads need them or another server read path |
| `protectedEnabled` | `false` | Protected topics; needs `decide`, trusted caller and private delivery |
| `supplementaryEnabled` | `false` | Publisher articles; needs the `publisher` port |
| `fullTextSearchEnabled` | `false` | Free-text search; needs the `search` port |
| `widerDiscoveryEnabled` | `false` | Search also returns eligible non-native help; needs `fullTextSearchEnabled` |
| `effectiveLocalePolicy` | required | `{ supported: Locale[], fallbacks: Record<Locale, Locale[]> }`, ordered, no loops |
| `routes`, `toolbarSlot` | `/help`, `/admin/help/coverage`; the host's top-right slot | The two page prefixes and where the one Help button sits; conflicts fail composition |
| `editorRoute` | none | A host path holding `{publicationId}`; Help links to it from a supplementary article for a caller who may edit. Help never calls Content Editor |
| `globalShortcut` | none | A key binding; refused if it is one the browser, operating system or assistive technology uses |
| `suppressionPolicy` | `[]` | `{ revision, rules: { source, topicId?, locale?, reason: 'safety'\|'legal' }[] }`, trusted, outside the release. It only narrows |
| `limits.variants` | 50,000 | Lower only; the implementation must handle at least 10,000 across 100 sources |
| `limits.assetBytes` | 10 MiB each, 1 GiB per build | Lower only |
| `limits.topicBytes`, `limits.metadataBytes` | 256 KiB, 32 KiB | Lower only; a larger topic is rejected, never cut |
| `limits.queryLength` | 256 code points | Lower only |
| `limits.pageSize` | 20 | 1 to 100 |
| `limits.fallbackLinks`, `limits.relatedTopics` | 8, 32 | Lower only |
| `limits.concurrency` | 32 queries per instance | 1 to 256 |
| `limits.providerTimeoutMs`, `limits.requestTimeoutMs` | 2,000, 5,000 | 100 to 30,000; the provider limit never exceeds the request limit |
| `limits.ratePerMinute` | 600 per caller | 1 to 6,000; per instance |
| `limits.cacheEntries`, `limits.cacheSeconds` | 1,000, 60 | 0 entries disables the cache; 0 to 3,600 seconds |
| `optionalFeedback` | absent | A separate approved host feedback facility; Help passes only the topic ID, with consent where needed, and stores nothing |

Settings may be chosen tighter. A change to the selected sources or schema needs a rebuild; a change to locale, area, scope, suppression or access policy invalidates affected views and caches.

## Host passes

`composeHelp(input: CompositionInput): Promise<Composition>`.

```ts
type CompositionInput = {
  corpus: Corpus                                  // from compileResources, for the installed release
  settings: HelpSettings
  resolveContext: ResolveHelpContext
  decide?: Decide                                 // required when protectedEnabled, or for coverage and status
  publisher?: HelpPublicationPort                 // required when supplementaryEnabled
  search?: HelpSearchPort                         // required when fullTextSearchEnabled
  reader?: ResourceReader                         // required for a provider location
  audit?: HelpAuditPort                           // required where evidence is mandatory
  logging?: HelpDiagnosticsPort
  clock?: () => string                            // ISO 8601 UTC; absent means no time claim
}
type Composition = {
  service: HelpService
  status: () => ReadinessSummary
  getHelpDocumentType: (version: '1') => HelpDocumentType
  getErrorDefinitions: (version: '1') => Catalogue        // helpErrorCatalogue
  getIndexProjection: (query: ProjectionQuery) => Promise<Outcome<ProjectionPage>>   // trusted server code only
  close: () => Promise<void>
}
```

`HelpSettings` is an object with the keys of [Settings](#settings), the `limits.*` rows nested under `limits`. `Assurance` is `{ level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number }`. `Catalogue` is Error Normalisation's.

Composition fails with a `TypeError` whose message starts `HELP_INVALID_` or `HELP_MISSING_` when a selected mode lacks its port, a setting is invalid or the corpus is not valid for the settings. It never substitutes a provider, default policy or fixture.

```ts
type HelpCallContext = {
  caller: { tenantId: string; subjectId: string | null; assurance?: Assurance }  // ADR-0012 shape
  area: 'public' | 'protected'
  siteId?: string
  workspaceId?: string
  locales: Locale[]                               // effective preference order, resolved by the host
  enabledFeatures: string[]
  correlationId: string
  clientKey?: string                              // the host's trusted key for limiting anonymous callers
}
type ResolveHelpContext = (event: unknown) => Promise<HelpCallContext | null>   // null: public, no rights
type Decide = (caller: HelpCallContext['caller'], action: string,
               resource: { type: 'help.topic' | 'help.context' | 'help.guide' | 'help.asset' | 'help.coverage' | 'help.status'
                           source: SourceName | null; id: string | null; scope: string; tenantId: string
                           siteId?: string; assurance?: Assurance }) => Promise<{ allowed: boolean; reason?: string }>
```

A `null` context is an anonymous caller in the public area, served in the default locale. Anonymous callers without a `clientKey` share one rate limit per instance. For coverage and status, `decide` gets `scope: 'help'`, `source` the queried source or `null`, and `id: null`.

The host binds trusted facts from the server only. Browser input never supplies identity, rights, tenant, area or installed release. `reason: 'step-up'` means assurance is insufficient. A throw, timeout or malformed answer from `decide` is a denial for protected content. When the host composes IAM Integration, its `resolveCaller` and `decide` fill these directly.

Other ports are Help's own receiving shapes. A provider adapter lives inside Help, never in the host; until the provider publishes a contract, only a conforming substitute can fill the port.

```ts
interface HelpPublicationPort {                   // Publisher, through its public server reads
  list(input: { siteId: string; locale: Locale; cursor?: string; limit: number }): Promise<{ items: PublishedHelp[]; nextCursor?: string }>
  get(input: { siteId: string; publicationId: string }): Promise<PublishedHelp | null>   // null: unpublished, withdrawn or hidden
}
type PublishedHelp = {
  publicationId: string; confirmedRevision: string
  source: SourceName; topicId: Key; appliesTo?: ReleaseRange; locale: Locale
  title: string; summary: string; body: RichTextNode[]
  linkedTopicIds: Key[]; href: string                       // always public: audience everyone, low risk
}

interface HelpSearchPort {                        // Search's public query contract
  query(input: { text: string; locale: Locale; sourceIds: SourceName[]; categoryId?: Key; type?: Topic['type']
                 contextKey?: Key; cursor?: string; pageSize: number; context: HelpCallContext; signal?: AbortSignal }):
    Promise<{ status: 'complete' | 'partial' | 'unavailable'; locale: Locale
              hits: { topicId: Key; revision: Revision; locale: Locale; matchClass: MatchClass
                      excerpt?: string; highlights?: { start: number; end: number }[] }[]
              nextCursor?: string; suggestions?: string[] }>
}
type MatchClass = 'exact-key' | 'exact-title' | 'title' | 'keyword' | 'summary' | 'body' | 'approximate'

interface HelpAuditPort {                         // Audit's public intake
  record(input: { action: 'help.coverage.read' | 'help.status.read' | 'help.access.refused'
                  outcome: 'allowed' | 'refused'; actorId: string | null; tenantId: string
                  scope: string; correlationId: string; occurredAt?: string }): Promise<{ state: 'accepted' | 'pending' | 'refused' | 'unknown' }>
}

interface HelpDiagnosticsPort {                   // Logging's diagnostic intake
  submit(input: { code: string; severity: 'debug' | 'info' | 'warn' | 'error' | 'fatal'
                  correlationId?: string; attributes: Record<string, string | number | boolean> }): void
}

interface ResourceReader {
  read(input: { ref: string; path: string; maxBytes: number; signal?: AbortSignal }): Promise<Uint8Array>
}
```

`logging.submit` never affects an outcome and is never called for a fault in its own chain. When evidence is mandatory and `record` does not answer `accepted`, the operation is refused as `help.unavailable`.

`compileResources(inventory, options?)` takes `{ resources: ResourceContributionRef[] }` and an optional `reader`, and answers `{ corpus?, findings: Finding[] }`. `corpus` is absent if any required finding exists. `validateResources` answers the findings only.

```ts
type Finding = { source: SourceName | null; severity: 'required' | 'optional'; code: FindingCode
                 locale?: Locale; key?: Key; path?: string; detail: string }   // detail never quotes content
type FindingCode =
  'schema' | 'duplicate-key' | 'foreign-namespace' | 'path-escape' | 'missing-file' | 'media-type' | 'too-large'
  | 'locale' | 'unsafe-content' | 'broken-link' | 'fallback-cycle' | 'category-cycle' | 'access-widening'
  | 'public-protected' | 'missing-required-topic' | 'stale-translation' | 'incompatible-release'
  | 'duplicate-source' | 'missing-manifest' | 'missing-translation' | 'orphan-topic' | 'absent-optional-link'
```

`missing-manifest`, `missing-translation`, `orphan-topic` and `absent-optional-link` are optional findings; every other code is required. An absent optional source drops its optional links. A source that contributes no help at all is not a fault.

The corpus is immutable, has a `generation` identifier and a public and a protected part. Its format is private and versioned: only the same release of Help reads it. It may be written into the application build, never into a source folder. It replaces the previous corpus as a whole, and a rollback restores the application and corpus together.

## Client and server functions

```ts
type Outcome<T> = { ok: true; value: T } | { ok: false; error: HelpError }
type HelpError = { code: ErrorCode; retry: 'yes' | 'no' | 'conditional' | 'unknown'; field?: string }
type ErrorCode = 'help.invalid-request' | 'help.invalid-resource' | 'help.not-found' | 'help.incompatible'
               | 'help.unavailable' | 'help.limit-exceeded' | 'help.internal'

type Call<T> = { event: unknown; input: T; signal?: AbortSignal }    // trusted context comes from resolveContext(event)

interface HelpService {
  resolveContext(call: Call<ContextQuery>): Promise<Outcome<ContextResult>>
  listTopics(call: Call<TopicQuery>): Promise<Outcome<Page<TopicSummary>>>
  getTopic(call: Call<TopicRequest>): Promise<Outcome<TopicResult>>
  listCategories(call: Call<CategoryQuery>): Promise<Outcome<Page<CategoryView>>>
  searchHelp(call: Call<SearchQuery>): Promise<Outcome<SearchPage>>
  getGuide(call: Call<GuideRequest>): Promise<Outcome<GuideResult>>
  getAsset(call: Call<AssetRequest>): Promise<Outcome<AssetResult>>
  getCoverage(call: Call<CoverageQuery>): Promise<Outcome<CoveragePage>>
  getStatus(call: Call<StatusQuery>): Promise<Outcome<StatusView>>
  getAccess(call: Call<AccessQuery>): Promise<Outcome<AccessView>>
}

type ContextQuery = { key: Key; locale?: Locale; fallbackToAncestors?: boolean }
type TopicQuery = { source?: SourceName; categoryId?: Key; type?: Topic['type']; locale?: Locale; pageSize?: number; cursor?: string }
type TopicRequest = { topicId: Key; anchor?: string; locale?: Locale }
type CategoryQuery = { parentId?: Key; source?: SourceName; locale?: Locale; pageSize?: number; cursor?: string }
type SearchQuery = { text: string; source?: SourceName; categoryId?: Key; type?: Topic['type']; contextKey?: Key
                     locale?: Locale; pageSize?: number; cursor?: string }
type GuideRequest = { guideId: Key; locale?: Locale }
type AssetRequest = { assetId: Key; for: { topicId: Key } | { guideId: Key }; locale?: Locale }
type CoverageQuery = { source?: SourceName; locale?: Locale; severity?: 'required' | 'optional'; code?: FindingCode; pageSize?: number; cursor?: string }
type StatusQuery = { source?: SourceName }
type AccessQuery = { area?: 'public' | 'protected'; workspaceId?: string }   // a hint, never authority
type ProjectionQuery = { source?: SourceName; cursor?: string; pageSize?: number }

type Page<T> = { items: T[]; nextCursor?: string; completeness: 'complete' | 'partial' }

type MatchState = 'exact' | 'fallback' | 'not-documented' | 'unsupported-version' | 'withdrawn' | 'unavailable' | 'absent'
type TopicResult = { match: MatchState; topic?: TopicView }
type ContextResult = TopicResult & { resolvedKey?: Key }
type GuideResult = { match: MatchState; guide?: GuideView }
type AssetResult = { match: MatchState; asset?: AssetContent }

type TopicSummary = { topicId: Key; source: SourceName; title: string; summary: string
  type: Topic['type']; release: ReleaseVersion; appliesTo?: ReleaseRange; revision: Revision
  requestedLocale: Locale; locale: Locale; direction: 'ltr' | 'rtl'; href: string
  publication?: { publicationId: string; confirmedRevision: string } }
type TopicView = TopicSummary & { match: MatchState; body: RichTextNode[]; sections: { anchor: string; depth: number; title: string }[]
  links: Record<Key, { title: string; href: string }>; assets: Record<Key, { mediaType: MediaType; alt?: string; decorative: boolean; caption?: string; transcript?: string; href: string }>
  related: TopicSummary[]; categoryIds: Key[] }
type CategoryView = { id: Key; label: string; parentId?: Key; path: { id: Key; label: string }[]; order: number; topicCount: number }
type SearchPage = Page<TopicSummary & { excerpt?: string; highlights?: { start: number; end: number }[]; matchClass: MatchClass }>
  & { locale: Locale; suggestions: string[] }
type GuideView = { guideId: Key; source: SourceName; title: string; locale: Locale; direction: 'ltr' | 'rtl'; release: ReleaseVersion; revision: Revision
  prerequisites: string; textAlternative: { topicId: Key; href: string }
  steps: (Omit<GuideStep, 'access' | 'instruction'> & { instruction: RichTextNode[] })[]; truncatedByAccess: boolean }
type AssetContent = { mediaType: MediaType; size: number; bytes: Uint8Array | ReadableStream<Uint8Array> }
type CoveragePage = Page<Finding> & { counts: { required: number; optional: number }; scope: 'all-permitted' | 'partial' }
type StatusView = ReadinessSummary & { activeReleases: Record<SourceName, ReleaseVersion>; providers: { provider: 'decide' | 'publisher' | 'search' | 'audit' | 'logging'; state: ReadinessState; observedAt?: string; reason?: string }[] }
type ReadinessState = 'disabled' | 'available' | 'degraded' | 'unavailable'
type ReadinessSummary = { state: ReadinessState; functions: Record<'lookup' | 'browse' | 'search' | 'supplementary' | 'protected' | 'coverage' | 'presentation', ReadinessState> }
type AccessView = { enabled: boolean; area: 'public' | 'protected'; surfaces: ('centre' | 'search' | 'context' | 'inline' | 'error' | 'guide' | 'coverage' | 'status')[] }
type ProjectionPage = { generation: string; items: HelpProjection[]; nextCursor?: string }
type HelpProjection = { topicId: Key; source: SourceName; locale: Locale; section?: string; revision: Revision; release: ReleaseVersion
  title: string; summary: string; keywords: string[]; synonyms: string[]; text: string; access: AccessIntent; href: string
  state: 'eligible' | 'withdrawn' }
```

`Key`, `SourceName`, `Locale`, `Revision`, `ReleaseVersion` and `ReleaseRange` are the branded strings defined under [Names, keys and revisions](#names-keys-and-revisions). `RichTextNode` is from `@nuxt-layers/rich-text`. All reads are free of effects, safe to repeat and need no idempotency key. A retry may see a new corpus or access decision.

### View-scope functions

For screens and other hosts that track context in the view. These never grant access and hold nothing on the server.

```ts
function createContextScope(options: { resolve(key: Key): Promise<boolean>; open(key: Key | null): void }): ContextScope
// resolve: whether a permitted topic exists for the key; open: show it, or the Help Centre for null
type ContextScope = {
  registerContext(input: { key: Key; parent?: Key; level: 'app' | 'artefact' | 'workspace' | 'screen' | 'section' | 'element'; active: boolean }): ContextHandle
  updateContext(handle: ContextHandle, input: { active?: boolean; focused?: boolean }): void
  releaseContext(handle: ContextHandle): void
  resolveActiveContext(): Key | null
  openHelp(input?: { key?: Key }): Promise<void>
  reportState(fact: Key, value: string | number | boolean): void    // a source-approved guide state fact
}
type ContextHandle = { readonly id: string }
```

### Context marker

The neutral data contract a UI component or any host uses to mark help without depending on Help:

```ts
type HelpContextMarker = { key: Key; parent?: Key; role: 'screen' | 'section' | 'field' | 'action' | 'error' }
```

It carries no content, selector, permission or user data. It is inert without Help: nothing is drawn and the screen still works.

### HTTP API

Optional, `httpEnabled: true`, under `/api/help`. Typed results are the JSON of `Outcome.value`; errors are RFC 9457 problem details built with `formatStandardError`. IDs are single encoded path segments; ambiguous encodings, traversal, repeated or unknown query parameters and empty values are refused.

| Method and path | Operation | Input | Permission |
|---|---|---|---|
| `GET /context` | `resolveContext` | `key`, `locale`, `fallbackToAncestors` | Topic access |
| `GET /topics` | `listTopics` | `source`, `categoryId`, `type`, `locale`, `pageSize`, `cursor` | Topic access per result |
| `GET /topics/:id` | `getTopic` | `anchor`, `locale` | Topic access |
| `GET /categories` | `listCategories` | `parentId`, `source`, `locale`, `pageSize`, `cursor` | Topic access per result |
| `GET /search` | `searchHelp` | `text`, `source`, `categoryId`, `type`, `contextKey`, `locale`, `pageSize`, `cursor` | Topic access per result |
| `GET /guides/:id` | `getGuide` | `locale` | Topic and step access |
| `GET /assets/:id` | `getAsset` | `topicId` or `guideId` (exactly one), `locale` | Topic and asset access |
| `GET /coverage` | `getCoverage` | `source`, `locale`, `severity`, `code`, `pageSize`, `cursor` | `help.coverage:read` |
| `GET /status` | `getStatus` | `source` | `help.status:read` |
| `GET /access` | `getAccess` | `area`, `workspaceId` | Public or current rights |

`getIndexProjection` is not a per-caller operation and has no route: Search takes the projection through composition. `GET /assets/:id` returns the media bytes with the declared type, `Content-Disposition` for non-images and `X-Content-Type-Options: nosniff`.

| HTTP | When |
|---|---|
| 200 | A valid read, including an empty list, a fallback and a normal context miss |
| 400 | `help.invalid-request` |
| 401 | No session for an operation that is known to be protected (`coverage`, `status`) |
| 403 | A denied known operation (`coverage`, `status`) |
| 404 | A missing or hidden resource, which look the same |
| 409 | `help.incompatible`, where the release facts may be shown |
| 429 | `help.limit-exceeded` for rate or concurrency |
| 503 | `help.unavailable` |
| 500 | `help.internal` |

Protected responses carry `Cache-Control: private, no-store`. A body, status, length, header or redirect never reveals that a hidden item exists. State-changing methods are not offered; any other method is 405.

## Rules and lifecycle

### Audiences and areas

| Rule | Effect |
|---|---|
| `everyone` | Low risk, `area: 'public'`, no sign-in and no IAM call |
| Public app area | Only `everyone` topics, even for a signed-in caller |
| Protected app area | `everyone` topics plus those `decide` allows for this caller now |
| `signed-in`, `staff`, `developer` | A session and an allowing `decide` for the declared permission and scope; assurance and recency enforced. A role name, route or sign-in alone never allows |
| Unknown audience, risk, area or decision | Not shown |
| IAM absent or failing | Only `everyone` topics in the area; protected reads fail closed |
| Host | May narrow or suppress; never widens a source's rule |

A category is shown only while it holds a topic the caller may read, and its count includes only those.

The same rules apply to titles, summaries, tags, links, categories, counts, suggestions, assets, projections, translations and guide steps. Filtering happens before ranking, counting and paging. A hidden item and a missing one give the same answer.

### Host and source extensions

A host adds topics, categories, labels and links for its own contexts under its own namespace. It may link to, filter or suppress native help, but never changes a source's instructions, keys, access or release claims. Anything attached to another source's context or category needs that source's `ExtensionPoint`, and only what the point allows; conflicting primary links are rejected. Message overrides do not authorise rewriting help.

### Finding a topic

1. Check input limits, feature state and release. Bind the trusted context.
2. Find the context or alias in the active corpus, for a release it applies to and a feature that is enabled. A context the caller may not see is `absent`.
3. Check source and topic access before using any fact about them.
4. Try the primary topic, then only the declared fallbacks, checking access, release and suppression at each step. Stop at a refusal, clash or loop; a refusal never reveals a later fallback.
5. Pick the language: the first of the request, then `effectiveLocalePolicy.fallbacks`, then the source default, that has a variant valid for the release. A stale translation or wrong-release variant is never used. The result states the requested and actual locale.
6. Return the topic or the state.

`fallbackToAncestors: true` repeats from step 2 with the declared `parent`, at most to the root. `exact` means the primary topic in the requested locale; any fallback topic, locale or ancestor is `fallback`. `not-documented` is a visible context with no topic; `unsupported-version` has content only for other releases; `withdrawn` is shown only to a caller who could otherwise read it, and is otherwise `absent`.

### Active context

The global Help action takes the last valid focused field, action or error in the current workspace, captured before focus moves to the Help control; otherwise the deepest active section, screen, workspace, artefact then app. At one level, the last valid activation wins, then key order. Hidden, disabled or inactive targets are ignored. Focus inside Help never replaces the source context. With no result, the permitted Help Centre opens. A panel that follows context updates; a panel pinned to an article stays until the user changes it, and rechecks release and access.

Navigation, locale change, sign-in, sign-out, expiry, tenant change, loss of rights or closing a view cancels outstanding requests; a late reply is dropped. Sign-out, expiry, lost rights, tenant switch or unknown IAM state also clears protected text, links, counts, results, history and caches. Closing Help never resets the task.

### Guides

A guide is `not-started`, `active`, `paused`, `completed` or `exited`, held only in the view. Only the user starts, pauses, resumes, moves and exits; Help never clicks, submits, fills fields or grants rights. A step is skipped only when its `condition` is known to be false. `expectedState` is confirmed by the source through the host; if it cannot be within `waitLimitSeconds`, the guide offers its text alternative or stops. A missing anchor never blocks. Access is rechecked at each step, and `truncatedByAccess` says that steps the caller may not see were withheld. Completion means the steps were traversed, never that the task worked.

Source state facts reach a guide only through `scope.reportState`; nothing else is read.

### Search, browsing and supplementary help

Contextual lookup, exact retrieval, categories, related topics and links use only the corpus. `searchHelp` uses only the `search` port: Help adds no index and no ranking. Every hit is rechecked against the corpus or publication for release, revision, access and suppression before it is returned. Search unavailable gives `help.unavailable` (never an empty list); partial coverage gives `completeness: 'partial'`; browsing continues.

Publisher articles are labelled supplementary and never silently replace native instructions. Publication and access are checked on every read, including search hits and direct links; withdrawn or unauthorised articles are `absent`, and protected text is never served stale. Publisher down leaves native help working and shows the supplementary source as unavailable. Supplementary articles are public only: audience `everyone`, low risk. Publisher's public reads serve a published article to anyone, so protected or restricted help must never be published through this type; use native protected help. Offering restricted articles needs Publisher to enforce audience-restricted reads, and would be a later, separately declared addition.

### Projections for Search

`getIndexProjection` pages the eligible topics of the active generation as data, one projection per locale, split at section anchors when a body exceeds 64 KiB. Withdrawn and suppressed topics appear as `state: 'withdrawn'`. It is offered to trusted server code only, and includes protected topics only when `protectedEnabled` is on; the consumer must enforce each projection's `access` before disclosure. The call does not need Search, and Search never calls Help to initialise.

### Concurrency, consistency and recovery

Reads are independent and bounded by `limits.concurrency`; a full instance answers `help.limit-exceeded` without queueing. Cursors are opaque, bound to query, corpus generation, locale, scope and caller, expire after five minutes and are refused (`help.invalid-request`) when any of those changes. Ordering is stable: category `order` then key; topics by category order then title collation then ID. Cached results are keyed by generation, caller scope, locale and policy, and never stand for a grant: every read rechecks. A provider call ends at `providerTimeoutMs`, the request at `requestTimeoutMs`; neither is retried inside one request. `signal` cancels.

At start-up, Help validates settings, ports, corpus and release before serving. A required fault leaves the affected operations unavailable; an optional fault leaves the rest working. `close()` refuses new work, cancels reads and releases readers, registrations, streams and caches. There is nothing to replay or restore. Instances share no state.

### Targets

Initial acceptance targets for native help on a documented test host, not measured results: warm p95 context resolution ≤ 100 ms and search ≤ 250 ms (including the provider, excluding network and rendering); warm p95 visible result ≤ 500 ms; build ≤ 60 s added for 10,000 variants with ≤ 1 GiB added peak memory; ≤ 256 MiB added runtime memory for the reference corpus.

### Security and privacy

Public packages hold only approved public data, including titles, keys and metadata. Protected files are compiled into a server-only part, kept out of client bundles, static exports, source maps and public caches; a host that cannot keep them private gets a composition failure. A static public-only app cannot offer protected help. Never store reading history or raw queries; never put raw search text in logs, analytics or shared cache keys. Apply OWASP ASVS L2, and L3 for sensitive operations, and the *Security standard* and *Privacy standard* entries.

## Errors

`helpErrorCatalogue` is an Error Normalisation `Catalogue` with `source: 'help'`; each `inputCode`, `code` and `messageKey` is the same token.

| Code | Category | Retry | When |
|---|---|---|---|
| `help.invalid-request` | `invalid` | `no` | Malformed key, language, query or cursor; correct it |
| `help.invalid-resource` | `invalid` | `no` | A resource fails validation; detail only to maintainers |
| `help.not-found` | `not_found` | `no` | The HTTP answer for a missing or hidden resource, or a coverage or status scope with nothing permitted |
| `help.incompatible` | `conflict` | `no` | No topic for this release |
| `help.unavailable` | `unavailable` | `conditional` | A required input or provider is not ready or timed out |
| `help.limit-exceeded` | `throttled` | `conditional` | A declared limit was exceeded; narrow or wait |
| `help.internal` | `internal` | `unknown` | An unexpected fault |

Normal absence and approved fallback are result states, not errors: a missing or hidden topic is `{ ok: true, value: { match: 'absent' } }` in the typed service and 404 over HTTP. No raw exception, path, query, hidden ID or private cause is ever public. A thrown provider error is caught and becomes `help.unavailable`. Errors are never raised while handling a failure of the same chain. The 401 and 403 answers carry Error Normalisation's generic public projection; Help invents no code for them.

## Permissions

| Public identifier | IAM permission to register | For |
|---|---|---|
| Topic access | The permission each source declares on the topic | Reading, browsing, searching, guides, assets |
| `help.coverage.read` | `help.coverage:read` | `getCoverage` |
| `help.status.read` | `help.status:read` | `getStatus` |

`helpPermissions` exports the two as Authorisation `PermissionDefinition`s (`effect: 'view'`, `risk: 'medium'`, `publicEligible: false`, `guestEligible: false`). The Help identifiers above are the design names; the IAM names are the form Authorisation's grammar accepts, and Help passes those to `decide`. A source maps its own permissions the same way and never relies on Help to translate a name. These two grant nothing about protected topics. Coverage and status show only the sources and fields the caller's scope allows.

## Screens

Only with `presentationEnabled: true`. All use UI controls, Theme Manager tokens and the Rich Text safe tree; a source ships no templates or styles, and the host writes no screen.

| Screen or surface | Default place | Uses |
|---|---|---|
| Help Centre | `/help` | `listCategories`, `listTopics`, `getTopic`, `searchHelp`, `getAccess` |
| Search results | `/help/search` | `searchHelp`, `getTopic` |
| Article | `/help/topics/:id` | `getTopic`, `getAsset` |
| Guided help | `/help/guides/:id` | `getGuide`, `getTopic`, `getAsset` |
| Coverage | `/admin/help/coverage` | `getCoverage`, `getStatus` |
| Context panel, inline help, error help | Components in the host's slots | `resolveContext`, `getTopic` |

The design's `presentHelp` operation is these components and `useHelp`; a host only places them.

| Component | Props | Emits | Draws |
|---|---|---|---|
| `HelpButton` | none | `open` | The single global top-right action |
| `HelpPanel` | `open: boolean`, `topicId?: Key` (pins the panel; otherwise it follows context) | `update:open` | The context panel |
| `HelpInline` | `context: Key` | `open(topicId)` | A short note or disclosure with a link to the guide |
| `HelpErrorLink` | `context: Key` | `open(topicId)` | A link to correction guidance beside an error |
| `HelpGuide` | `guideId: Key` | `exit`, `complete` | Guided steps |

A local component renders nothing when the topic cannot be shown. None has slots. `useHelp()` returns `ContextScope` for the current view plus `resolveContext`, `listTopics`, `getTopic`, `listCategories`, `searchHelp`, `getGuide`, `getCoverage`, `getStatus` and `getAccess`, each taking the operation's input and `{ signal? }` and answering its `Outcome`; the server establishes the caller.

Every screen keeps unsaved work and returns focus to the control that opened it; non-modal views trap no focus; states for loading, empty, partial, failed and unavailable are distinct; language and direction are marked; back and forward, copy link and print work. Screens meet WCAG 2.2 AA, including 3.3.5, and the *Presentation standard* entry in light, dark and high-contrast modes and with right-to-left text.

### Native help and messages

Help ships `help/` contexts `help.centre`, `help.search`, `help.article`, `help.context`, `help.inline`, `help.error`, `help.guide` and `help.coverage`, with keys for its fields, actions and error codes, in `en-GB`. Its messages are in `i18n/`, namespaces `help.centre.*` to `help.coverage.*` plus each error code. Both use the same public contribution rules as any source. An implementation must publish the complete message key list, parameters and plural forms with this contract's first implemented release.

## Headless surface

A screen the host draws in place of the layer's must:

- take the caller, area and release only from the server, never from a request, and decide nothing;
- draw bodies only from the safe tree, never as HTML, with links and images through the answer's `links` and `assets`;
- send nothing that reveals a hidden item: same response for absent and refused;
- cancel and clear state as under [Active context](#active-context);
- show the actual language, direction, source and release, and any supplementary label;
- set `Cache-Control: private, no-store` on protected pages.

## Provided to and consumed from others

| Other | Direction | What | If absent or failing |
|---|---|---|---|
| Sources | Consumes | `help/` contributions, context keys, markers | No help for that source |
| Rich Text | Requires | `parseRichText`, `checkRichText`, safe tree, `document` profile | Compilation and composition fail |
| Error Normalisation | Requires | `normaliseError`, `formatStandardError` | Composition fails |
| Authentication, Identity, Authorisation, or IAM Integration | Optional | Caller context and `decide` | Only public help |
| Publisher | Optional | Published articles; Help provides the `help` document type | Native help only |
| Search | Optional | Query port; takes Help's projections | No free-text search |
| Audit, Logging, Clock, Reporting | Optional | Evidence, diagnostics, time, scoped counts from `getCoverage` | See [Host passes](#host-passes) |
| UI, Theme Manager | Required for screens | Controls, safe-tree renderer, markers, theme | No screens; the core works |
| Content Editor | Host link only | Editing of supplementary articles | No edit link |
| Localisation | None at run time | Sources may translate their files with it | Bundled variants |

Help is never a dependency of a source's own function, and UI never imports Help. Logging contributes help files and context keys as data; only Help calls Logging's diagnostic intake.

### Publisher document type

`getHelpDocumentType('1')` answers the declaration the host passes to Publisher's `definePublisherDocumentType`. Publisher's own title, summary and locale are used.

```ts
{ type: 'help'
  label: { one: 'Help article'; many: 'Help articles' }
  fields: z.strictObject({
    source: z.string().max(40), topicId: z.string().max(96), appliesTo: z.string().max(100).optional(),
    body: richTextSchema({ profile: 'document', max: 262144 }),
    linkedTopicIds: z.array(z.string().max(96)).max(32).default([]) })
  address: { kind: 'none' }
  listing: { listable: true; order: 'title-asc'; filterable: ['source'] }
  lifecycle: { approval: true; scheduling: true } }
```

Publishing it publishes it to everyone. Help owns no revision, address or approval, and ignores an article whose `source` or `topicId` is not in the corpus's namespaces.

## Test doubles

A conforming double implements the same types and behaviour with an in-memory corpus built from real manifests, and must reproduce: audience and area rules; masking of hidden as absent; every `MatchState`; fallback order and stale-translation refusal; cursor binding and expiry; suppression; `help.unavailable` for a failed or timed-out provider; `help.limit-exceeded`; and no effect from repeats. `createHelpFakes(seed?: { context?: Partial<HelpCallContext>; allow?: string[]; publications?: PublishedHelp[]; hits?: Awaited<ReturnType<HelpSearchPort['query']>>['hits'] })` from `@nuxt-layers/help/testing` answers `{ options, state }`: `options` holds `resolveContext`, `decide`, `publisher`, `search`, `audit`, `logging` and `clock` for `composeHelp` (`allow` lists permitted actions; everything else is denied), and `state.fail(port)` and `state.restore(port)` simulate outages while `state.records` lists audit and diagnostic calls. A double never becomes a production path, and no production composition may select one.

## Verification

Tests and builds run in CI or on the owner's environment. Acceptance evidence must show at least:

- the compiler refuses every required `FindingCode` and reports optional ones;
- two independently packaged sources and the host's help combine with no manual topic registration, copies or namespace replacement, and developer files never enter the corpus;
- the public area shows only `everyone` topics, and protected reads follow current decisions for visitor, signed-in, staff, admin, developer and operator grants, tenant switch, expiry, revocation and IAM outage, with no leak through lists, counts, search, links, assets or late replies;
- typed and HTTP reads return the same outcomes, and disabled HTTP leaves headless use working;
- a compatible source upgrade needs no consumer edit and a rollback restores the matching corpus without reviving suppressed content;
- selected search, supplementary help and audit work with real providers, and their failure leaves native browse and lookup;
- one global button, correct context capture, keyboard and screen-reader use, visual acceptance in light, dark and high contrast;
- a clean TypeScript consumer without Nuxt, and a Nuxt minimal host within 50 lines;
- the [targets](#targets) on the reference corpus.

## Compatibility

Compatible additions are optional properties, new error `field` values, new finding codes marked optional and new operations. Breaking changes are removal or renaming, a change of meaning or default, a new required input or manifest property, a new required finding code, wider disclosure, and any change to access rules. A manifest `schemaVersion` the compiler does not know fails with a clear finding; supported older versions are converted by the compiler. Unknown access semantics are never ignored.

## You will hit this

- **Hidden is absent.** Do not tell a user that a topic exists but is refused.
- **Do not register topics in the host.** List the package once.
- **A new translation is stale after the default text changes** until the source records the new `reviewedSourceRevision`.
- **A renamed heading breaks its links** and fails the build.
- **An empty search result and an unavailable search differ.** Show them differently.
- **A rollback restores help, not access.** Suppression and IAM stay current.
- **A public package is public.** Hiding a topic on a screen does not protect a file in a public release.
- **Help is not the error message.** Keep the label and the fix on the source screen.

## Open reconciliation

These need their owners. None blocks building a consumer or a double against this contract; each blocks the stated mode until closed.

| Gap | Owner | Blocks |
|---|---|---|
| UI's published contract has no safe-tree renderer, help-marker slot or dialog and popover components; UI's design has them | UI | Graphical mode. Help must not add a second renderer or component set |
| No published Search contract. Help's query port and projection shape above are its receiving requirements; Search's designed `QueryRequest` carries the relevance rules, and its projection text limit of 64 KiB per variant requires section projections | Search | Full-text and wider discovery |
| Publisher's design allows entitled viewers, but its published contract serves published documents to anyone | Publisher | Restricted supplementary articles, which this contract therefore does not offer |
| Clock publishes its help with front matter and no `help/manifest.json` | Clock | Showing Clock's help; adding a manifest is compatible |
| Logging publishes only a target diagnostic contract; Error Normalisation is partly implemented | Their owners | Real-provider verification |
| No published contracts for Clock-timed signals beyond `now()`, Reporting's source port or Localisation | Their owners | Those optional features only |


## Scheduler resources

Consume Scheduler's versioned help contribution under namespace scheduler, release and schemaVersion 1, public/protected resource access, location help/ and declared message keys; only through release-owned Help contribution admission, with current source/disclosure permissions for protected topics. Unknown schema, missing resource, withdrawal or unavailable authorization does not expose fallback protected material; Scheduler's headless operation is independent of Help. Help owns publishing and navigation; Scheduler owns resource content.
