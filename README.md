<picture>
  <source srcset="assets/readme-banner.webp" type="image/webp">
  <img src="assets/readme-banner.png" alt="LexLean MCP: Formal-language tools, UOR Foundation" width="100%">
</picture>

# LexLean MCP

AI-assisted technical writing needs a way to check that a formal document means what its author intended, rather than trusting a language model's prose alone. LexLean MCP connects language-model clients to [LexLean](https://github.com/UOR-Foundation/LexLean) through the Model Context Protocol (MCP). Its tool layer handles formal documents, vocabulary, drafts, verification and evidence; its gateway uses the separately maintained [MCP protocol core](https://github.com/UOR-Foundation/MCP).

**Status: a source-level implementation with recorded tests and a published v0.1.0 GitHub release, not an established production MCP service.** The modeled and executable surfaces have different evidence boundaries.

[Current status](#status) · [Evaluate the project](#evaluate-the-project) · [Product model](#model) · [Repository guide](#repository) · [Tools](TOOLS.md) · [Threat model](SECURITY.md) · [Evidence](VERIFICATION.md)

[![Release](https://img.shields.io/github/v/release/UOR-Foundation/lexlean-mcp)](https://github.com/UOR-Foundation/lexlean-mcp/releases) [![Product maturity: evolving](https://img.shields.io/badge/product-evolving-718096)](#status) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-718096)](LICENSE-MIT)

## Status

LexLean establishes meaning over the UOR Atlas; the MCP layer adds no independent meaning. The intended presentation boundary is the canonical rendering of a verified LexLean module, bound to its signed attestation. The protocol core is implemented separately in LexLean and evaluated by MCP's own pinned conformance oracles. Read [GATEWAY.md](GATEWAY.md) and [GATEWAY-CONFORMANCE.md](GATEWAY-CONFORMANCE.md) for the actual gateway and its test boundary, including failures on the exact waiting list that remain failures.

| Surface | Source and evidence boundary |
| --- | --- |
| Engine tools | [TOOLS.md](TOOLS.md) describes check, snapshot, format, build and explain; the gateway workspace contains behavior tests. The pinned fixture register FX-01 to FX-08 covers 298 upstream negative fixtures according to [FIXTURES.md](FIXTURES.md); 285 are in scope. QUALITY.md reports a different total, so consult the register for the exact population rather than inferring complete coverage. |
| Profiles and drafts | [PROFILES.md](PROFILES.md), [DRAFTS.md](DRAFTS.md): the model-side profile identity (PF-01 to PF-09), language rule LLC0103, Atlas profile (293 entries, 86 modules at its recorded pin), Unicode 17.0.0 NFC decision (NF-01 to NF-15), admission, provisioning and gateway tool paths. |
| Verification and presentation | [VERIFIER.md](VERIFIER.md), [SIGNING.md](SIGNING.md), [PRESENT.md](PRESENT.md): verification task isolation, signed records, attested presentation and export have implementation and test records. Read the limitations in those documents; these are not evidence of an accepted live deployment. |
| Observability | [OBSERVABILITY.md](OBSERVABILITY.md): OB-01 to OB-10 model redacted records, eight indicators, alerts, trace context and notifications; OB-11 onward describes runtime telemetry and tests. Operator alert routing remains outside this implementation. |
| Persistence and lifecycle | [STORE.md](STORE.md): ST-01 to ST-09 cover layout, backup, retention, drift, rollout and rollback as a record-resolution model; AC-14 to AC-17 do not establish end-to-end operational acceptance. |
| Threat and quality models | [SECURITY.md](SECURITY.md) records seven executed risk measurements, two pending and one residual; path admission and the symlink control are separately bounded. [QUALITY.md](QUALITY.md) records seven executed measures, Q5 pending, and a pending Q1 clause for verification of uor-atlas. These are model/test statuses, not a fresh acceptance result for this README. |
| Deployment | [DEPLOYMENT.md](DEPLOYMENT.md): modeled five-service loopback system, image-level and readiness evidence; the composed deployment and published service images are not established there. |

The product model uses LexLean language 1.2 notation in [src/](src/), with its compiler and imports pinned by [lexlean.lock](lexlean.lock). The claim register [model/ids.toml](model/ids.toml), generated [CONFORMANCE.md](CONFORMANCE.md), [FEATURES.md](FEATURES.md) (13 features and six journeys in the recorded model) and [OWNER-VALUES.md](OWNER-VALUES.md) describe the source, authority, owner-set parameters and registered checks. Unicode tables derive from the four pinned Unicode Character Database files and unicode-normalization 0.1.25 as described in the model inventory below. The [MODEL-CHECK.md](MODEL-CHECK.md) explains the SDK model-check boundary; [prismpm.lock](prismpm.lock) selects a development SDK candidate, not a production-service guarantee.

The [v0.1.0 release record](https://github.com/UOR-Foundation/lexlean-mcp/releases/tag/v0.1.0) exists, with no attached binary assets observed. It does not establish a running public endpoint or complete deployment acceptance. The declared v0.1 scope is Streamable HTTP on loopback, one principal and no authorization; do not expose that binding as a remote multi-user service. See [deployment limitations](DEPLOYMENT.md#not-met) and the separate [hosted-binding issue](https://github.com/UOR-Foundation/lexlean-mcp/issues/83).

## Evaluate the project

Start with [the engine-tool contract](TOOLS.md#what-a-tool-returns). Locate lexlean_check and its project, files and all inputs; then read the refusal rule for supplying all together with a non-empty files list. The documented expected result is JSON-RPC error -32602, not a successful Engine result. Compare that boundary with the [gateway conformance evidence](GATEWAY-CONFORMANCE.md#the-verdict), which distinguishes actual passes from waiting failures and skipped scenarios. This document-first exercise explains a concrete contract without requiring a running MCP endpoint.

For a source checkout, the complete repository acceptance command is `just vv` in the exact configured SDK; see [CI.md](CI.md), [Justfile](Justfile) and [the development container](.devcontainer/devcontainer.json). The gateway's additional test and build paths are in CI.md. This README revision has not replayed the native tools, full acceptance or a live client journey.

## Model

The inventory below describes the formal modules and the historical boundaries of their model-side slices. Use the current status table and linked implementation evidence above for later gateway work; the presence of a theorem is not proof of an operational service.

| Path | Owner |
| --- | --- |
| `src/` | authoritative LexLean model modules |
| `language/prism.arch/` | the architecture vocabulary lexicon, a copy of PrismPM main at `d11ace6f` (authority `A-PRISMPM-ARCH`, FJ-09) |
| `language/prism.sec/`, `language/prism.qual/` | the security and quality vocabulary lexicons, copies of prism-code's |
| `language/lexleanmcp.titles/` | the lexicon phrases that title this repository's modules |
| `lexlean.toml`, `lexlean.lock` | LexLean project and its locked package closure |
| `lakefile.toml`, `lean-toolchain`, `lake-manifest.json` | Lean workspace bound by `lexlean.lock` |

| Module | Content |
| --- | --- |
| `Product` | identity, owner, server identity, protocol core, source policy, platforms, and the owner-set version (bound, #19) |
| `Architecture` | the ISO/IEC/IEEE 42010 architecture description in the `prism.arch` vocabulary: 8 stakeholders, concerns C1 to C8, the component, security and quality viewpoints, 10 components and 11 edges, checked by `architectureDescriptionHolds` |
| `Security` | the threat model in the `prism.sec` vocabulary: assets A1 to A6 tied to architecture components, risks R1 to R10 with impact and an owner-set likelihood (bound, #19), controls K1 to K9, four security activities, and a measurement per risk; `securityValid` and `riskChainHolds` prove that every risk has a measurement and that R10 is the only risk without a control, recorded as residual. The original model-side R5 measurement is observed by path admission (`SM-01`); the current Security module and SECURITY.md record the later measurements, including materialization's symlink refusal. R6 and R9 remain pending and R10 residual. the risks are `Foundation.Sec::Risk` records, which the SDK projector reads. [SECURITY.md](SECURITY.md) holds the evidence and the planted defects |
| `Quality` | the quality model in the `prism.qual` vocabulary, ISO/IEC 25010:2023: requirements Q1 to Q8, each a characteristic, subcharacteristic, requirement, measure chain with an all-or-none threshold, realized by components of the quality view; `qualityValid` and `qualityChainHolds` prove the chains complete. The model records Q1 to Q4 and Q6 to Q8 as executed (`executedMeasuresAreQ1ToQ4AndQ6ToQ8`); Q5 remains pending (`measuresPendingAreQ5`). The pending Q1 clause is verification of uor-atlas. The earlier tool/CLI, API map, no-child-process and diagnostic measures remain documented in QUALITY.md, alongside later measures. [QUALITY.md](QUALITY.md) holds the evidence and the planted defects |
| `Effects` | the closed host effect set of issue #7 (the declaration half): the ten effects E1 to E10 (`store.get`, `store.put`, `engine.check`, `engine.snapshot`, `engine.format`, `engine.build`, `verify.start`, `verify.control`, `lexicon.read`, `attestation.lookup`) as an `Effect` inductive with a wire tag (its position, a four-octet big-endian frame) and a dotted wire name each; `encode` and `encodeName`; a total `decode` from a `Wire` to `Result Effect Refusal` with the typed refusals `UnknownId`, `UnknownName` and `MalformedFrame`; `decodeEncode` and `decodeEncodeName` (decode inverts encode, by cases on the effect); the negative theorem `decodeSound`, which holds for every wire and is proved by cases and induction, not decided on examples; distinct tags and names; the four `Engine` calls tied one to one to E3 to E6; the Q6 check that no name contains a tool name or an MCP method name; and one acceptance vector per effect, by frame and by name, with the three refusals. The declaration originally preceded the generated adapter; GATEWAY.md documents the later gateway implementation and its separate evidence. [EFFECTS.md](EFFECTS.md) holds the wire, the vectors, the mapping to PrismPM#216 and the planted defects |
| `Identity` | the pure part of profile identity (#8) and draft identity (#9): length-prefixed framing of fields and counted lists over octet strings, with a proved left inverse (`fieldsRT`, `listRT`, `profileRT`, `draftRT`), so two different profiles or drafts have different preimages whenever every field is shorter than 2^64 - 1 bytes; domain separation of the two preimages; canonical order for everything that is a set: file and source rows sort by path octets and review records sort by their octets (unsigned, lexicographic), so an ID depends only on what a profile or draft contains and never on the order its parts were produced in, and a duplicate path or a duplicate review record is a typed refusal (`DuplicatePath`, `DuplicateReview`); the frame labels `domain`, `files`, `file`, `reviews`, `review`, `toolchain`, `profile`, `sources` and `source` are part of every ID, and the draft preimage frames the profile ID as its 32 raw digest octets; the `Bytes` to octet bridge; `profileId` and `draftId` as SHA-256 of the preimage, checked against vectors from an independent implementation. It does not claim SHA-256 collision resistance |
| `NfcTables` | generated by `cargo run -p nfc-tables --example generate_tables` from the pinned Unicode Character Database 17.0.0 files in `crates/nfc-tables/ucd/` (SHA-256 pinned in `model/authorities.toml`): the combining classes, the composition exclusions (`Full_Composition_Exclusion`) and the canonical decompositions packed as five sorted tables behind a 30-octet header (the full tables, as two artifacts because a list-backed `Bytes` literal of about 26 000 octets exceeds the elaborator's recursion depth), a small sample image of the same layout for the kernel-checked instances, and the constants `fastBound`, `decomposesFrom`, `decompositionDepth` and `lowLength`. Never edit it: `cargo test -p nfc-tables` compares it with a fresh generation byte for byte |
| `Nfc` | the NFC decision: UTF-8 reader, canonical decomposition (Hangul by arithmetic), canonical ordering by combining class, canonical composition with the composition exclusions, and equality with the input (exact; not Quick_Check). It reads the tables by binary search. Every recursion over the input is a tail call, which the export renders as a loop, so the production root `nfcRun` declares no `recursion` effect and needs no stack that grows with the input. `nfcRun` is exported to Rust (`crates/nfc-oracle`), where every line of `NormalizationTest.txt` is run against it. 30 instance theorems are kernel-checked on the sample image |
| `Admission` | path admission as a total function from a path and the source roots to `Admitted` or a typed `Refusal`: UTF-8, NFC (`NotNfc`, decided by `Nfc` on the Unicode 17.0.0 tables of `NfcTables`), relative, no empty, `.` or `..` component, under a source root, `.lex.tex` suffix; `max_files` counts rows and `max_bytes` counts content lengths only, not path bytes (as LexLean's `max_total_source_bytes` counts source bytes), both as parameters whose values are owner-set (#19); `admittedPathHasNoDotDot` proves that an admitted path has no `..` component. `admitPath` is `admitPathWith` the full tables; the kernel-checked NFC instances run `admitPathWith` on the sample image (see `NfcTables`). The root `admitRun` (tables, roots and path in; the verdict as `[0]` or `[1, index of the Refusal constructor]` out) is a production root exported to Rust and run on the full tables by `crates/nfc-oracle`; its stages (`splitInto`, `componentsStage`, `hasSuffix`, `rootsStage`) are tail-recursive, and they use `Nfc` list functions rather than `Identity`'s, which are not executable. Draft admission (`admitDraft`, #9) decides in this order: the path refusals of the rows in row order (`rowsStageWith`), `TooManyFiles`, `TooManyBytes`, then `DuplicatePath` (a path that occurs twice among the rows, compared as octets; `Refusal.DuplicatePath` is last, so the indices of the other refusals are unchanged). The duplicate scan runs only on a draft the limits admit. It sorts the paths by octets (unsigned, lexicographic, as `Identity` orders rows) with a bottom-up merge sort whose merges are tail calls (`singletonRuns`, `mergeInto`, `mergePairs`, `sortRuns`, with fuel for termination) and compares neighbours (`adjacentRepeat`), so it makes O(n log n) comparisons. The stages that run over the rows (`rowsStageWith`, `countRowsInto`, `totalBytesInto`, `pathsInto` and the sort) are tail-recursive. The root `admitDraftRun` (tables, `max_files`, `max_bytes`, roots and rows in; the verdict as `[0]` or `[1, index]` out) is a production root exported to Rust (`crates/nfc-oracle`, package `lexlean_mcp_draft_admission`) that declares no `recursion` effect |
| `Sha256` | the LexLean standard library module `Sha256` (FIPS 180-4), a byte-identical copy of `stdlib/src/Sha256.lex.tex` from LexLean v0.4.0 at `e0b74b8` (register row SL-02). The module name must equal its path, so it is `src/Sha256.lex.tex` and not under `src/Foundation/` |
| `Observability` | the observability model of #16: the telemetry records with every free-text field typed `Redacted`, a type with one value, so that no record holds module text or a lexicon search query (kernel-checked over all constructors); the eight service level indicators S1 to S8 as data; the alert predicates on classes 2, 3 and 70, a failed child group end, a profile drift and a signing failure, with the thresholds read from `OwnerValues`; `traceparent`, `tracestate` and `baggage` extraction from a request's `_meta` with typed refusals; and the closed set of emitted notifications, which excludes `notifications/message`. The later runtime telemetry implementation and its planted defects are in [OBSERVABILITY.md](OBSERVABILITY.md); operator alert routing is not built here |
| `OwnerValues` | the values of #19 that no source determines, each bound to the proposal of [OWNER-VALUES.md](OWNER-VALUES.md): signing and `request-state-key` custody and rotation, `verify.width`, `verify.memory_kib`, `verify.concurrency`, `rate.tool_calls`, `rate.window_ms`, `draft.max_bytes`, `draft.max_files`, the two retentions, `cache.ttl_ms`, `listen.port`, the service level objectives S1 to S8 and the 17 profiles; the kernel-checked theorems bind the ranges, and `cargo test -p repo-model` (OV-01 to OV-03) holds the sources, the table, `lexlean.toml` and `Cargo.toml` to one statement |
| `Features` | the features F1 to F13 and journeys J1 to J6 (#18) as `Foundation.Arch::Feature` and `Foundation.Arch::Journey` definitions with the interface calls and acceptance rows they name, and the kernel theorems that restate PrismPM's rules PP2014 to PP2018 over them (`featuresModelHolds`) |
| `Store` | the store, persistence and lifecycle model of #13 (register `ST-`): the seven directories of `lexlean-mcp/store/1` with their wire names, the backup set (`verifications`, `keys`, the drafts references), retention as total functions of the bound owner values, the drift check as a total function with the decision order lock, ID, toolchain, the rollout, rollback, upgrade and retirement machine, and AC-14 to AC-17 as theorems over a record-resolution model that rest on `Identity`'s round trip of the profile preimage (`profileRT`) and claim nothing about SHA-256. Signing remains abstract in this model-side slice; SIGNING.md documents the later implementation and its limits. [STORE.md](STORE.md) holds the claims, what is not met and the planted defects |
| `Profiles` | the model-side slice of #8 (register `PF-`): the profile file set outside the source roots, matched by whole path component, the profile ID over it through `Identity`, the language rule with `LLC0103`, and the Atlas profile data (293 entries, 86 modules) with the check that all of them are served (`profilesModelHolds`) |
| `Deployment` | the loopback deployment of #17 (register `DP-`): `mcp-loopback` as a `Production.HostEffectSystem::SystemModel`, the gateway the one `api` on the host network with the listener on `127.0.0.1` at `listen.port`, the other four services on the internal network `backend`, the signing key the signer's alone, the 15 effects of the gateway's host protocol and the digest of its application declaration; `deploymentIsValidForEveryNamedBuild` proves the model valid for every build that names its five images, and only for such a build. [DEPLOYMENT.md](DEPLOYMENT.md) holds what is not met and the planted defects |
| `Production.Core`, `Production.HostEffectSystem` | PrismPM's host-effect system profile, `prismpm/system-model/3`, byte-identical copies of `stdlib/src/Production/` of PrismPM main at `ecb594bd`, the merge of PrismPM#502 (DP-01) |
| `Foundation.Arch` | the architecture vocabulary, a byte-identical copy of `stdlib/src/Foundation/Arch.lex.tex` of PrismPM main at `d11ace6f` (FJ-09) |
| `Foundation.Sec`, `Foundation.Qual` | the security and quality vocabularies (copies of the PrismPM stdlib modules, as in prism-code) |

## Repository

This is an instance of the [UOR template](https://github.com/UOR-Foundation/template).

- [AGENTS.md](AGENTS.md) sets the rules every change follows (R1–R6).
- [TEMPLATE-CONTRACT.md](TEMPLATE-CONTRACT.md) defines inherited policy and the
  SDK and template update process.
- [VERIFICATION.md](VERIFICATION.md) defines the acceptance boundary; `just vv`
  is the complete gate.
- [FEATURES.md](FEATURES.md) states the origin of each feature and journey, the rows that
  need the owner, and the defects planted in the theorems that check them.
- [EFFECTS.md](EFFECTS.md) states the host effect set, its wire, its acceptance vectors, the
  mapping to PrismPM#216 and the defects planted in its gates.
- [TOOLS.md](TOOLS.md) states what `lexlean_check`, `lexlean_snapshot`, `lexlean_format` and
  `lexlean_build` return, how an answer of the Engine becomes a tool result, how the tool is
  compared with the CLI, and the defects planted in those tests.
- [FIXTURES.md](FIXTURES.md) states the counts and the classes of the AC-07
  fixture register and the defects planted in its gates.
- [QUALITY.md](QUALITY.md) states what the recorded quality measures show,
  what they do not, and the defects planted in their gates.
- [OBSERVABILITY.md](OBSERVABILITY.md) records the defects planted in the
  observability theorems, the command that rejects each and the restore.
- [STORE.md](STORE.md) states what the store model claims and does not claim
  and the defects planted in its laws.
- [MODEL-CHECK.md](MODEL-CHECK.md) states what `prismpm check` validates on the model (MC-01 to
  MC-03), the defects planted in it, and what it lets through.
- [SIGNING.md](SIGNING.md) states what the signer of the verification records claims
  (SG-01 to SG-13), what is not met, and the defects planted in its gates.
- [VERIFIER.md](VERIFIER.md) states what the verifier process claims (VP-01 to VP-06): one process
  for each task, the queue, the cancel, the lost verifier and the sweep of its session.
- [ENGINE-HOST.md](ENGINE-HOST.md) states what the engine host claims (EH-01 to EH-04): the four
  Engine calls in a program of their own, what is not met, and the defects planted in its gates.
- [PROFILES.md](PROFILES.md) states what the profiles model claims and does not
  claim and the defects planted in its laws.
- [DEPLOYMENT.md](DEPLOYMENT.md) states what the deployment model claims (DP-01 to DP-04), what is
  not met, and the defects planted in its gates.
- [CI.md](CI.md) describes the workflow that runs every gate that works without
  the SDK, and how to read its failures.

Licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
