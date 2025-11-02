# Nova Star Maker — Production-grade Mobile Video Editing Platform

*Nova Star Maker* — a cross-platform, performance-first mobile video editing application with a Flutter user interface and a native media engine. It is written with engineering rigor and product discipline: clear architecture, determinism, observability, security, and production release practices.

---

# Table of contents

- [Nova Star Maker — Production-grade Mobile Video Editing Platform](#nova-star-maker--production-grade-mobile-video-editing-platform)
- [Table of contents](#table-of-contents)
- [1. Overview](#1-overview)
- [2. Product vision \& non-negotiables](#2-product-vision--non-negotiables)
- [3. High-level architecture](#3-high-level-architecture)
- [4. Core components and responsibilities](#4-core-components-and-responsibilities)
  - [4.1 Flutter UI (Presentation + Interaction)](#41-flutter-ui-presentation--interaction)
  - [4.2 Native Media Engine (C++ / Rust)](#42-native-media-engine-c--rust)
  - [4.3 Proxy Manager](#43-proxy-manager)
  - [4.4 Exporter](#44-exporter)
- [5. Data model \& project manifest (summary)](#5-data-model--project-manifest-summary)
- [6. Runtime flows (edit → preview → export)](#6-runtime-flows-edit--preview--export)
  - [6.1 Edit flow (example)](#61-edit-flow-example)
  - [6.2 Preview flow](#62-preview-flow)
  - [6.3 Export flow](#63-export-flow)
- [7. Export profiles, encoding strategy, and determinism](#7-export-profiles-encoding-strategy-and-determinism)
  - [Export profiles (examples)](#export-profiles-examples)
  - [Encoding policy](#encoding-policy)
  - [Determinism \& traceability](#determinism--traceability)
- [8. Performance budgets \& device strategy](#8-performance-budgets--device-strategy)
- [9. Security, privacy \& compliance](#9-security-privacy--compliance)
- [10. Subscription \& monetization architecture](#10-subscription--monetization-architecture)
- [11. Observability, telemetry \& SLOs](#11-observability-telemetry--slos)
- [12. Developer standards — code \& architecture expectations](#12-developer-standards--code--architecture-expectations)
  - [12.1 General](#121-general)
  - [12.2 Rust / C++ engine](#122-rust--c-engine)
  - [12.3 Flutter UI](#123-flutter-ui)
  - [12.4 Naming \& style](#124-naming--style)
- [13. Testing strategy \& CI/CD](#13-testing-strategy--cicd)
- [14. Release checklist \& App Store readiness](#14-release-checklist--app-store-readiness)
- [15. Roadmap](#15-roadmap)
- [16. Appendix — artifacts \& document index](#16-appendix--artifacts--document-index)
- [Final notes — tone \& expectations](#final-notes--tone--expectations)

---

# 1. Overview

**Nova Star Maker** is designed to be the best mobile-first editor for creators and influencers who demand speed, reliability, and publish-ready output without the desktop complexity. The product combines:

* a Flutter-driven UI for a polished cross-platform experience,
* a native, deterministic media engine (C++ / Rust) for decoding, compositing, and exporting,
* hardware-first encoding with FFmpeg as a disciplined fallback,
* an offline-first experience with on-demand cloud options for heavy jobs,
* a clear data model and manifest system so edits are deterministic and portable.

---

# 2. Product vision & non-negotiables

**Vision:** empower creators to make studio-quality videos on phones.
**Primary success criteria (MVP):**

* Usability: any user can create, edit, and export a 30–60s social video within 5 minutes.
* Performance: timeline scrubbing at proxy resolution on 95% of supported devices with no jank during basic operations.
* Quality: exports meet social platform standards (1080p @ 30/60fps) with predictable final renders.
* Stability: production crash rate < 1% on the monitored device matrix.

**Non-negotiables**

* Deterministic renders: same project manifest + assets → identical render output (bit-for-bit objective where possible).
* Privacy-first: *no automatic upload of user media.* Cloud render or backups require explicit opt-in.
* Modularity: large binaries, ML models, and optional plugins must be downloadable on demand.
* Platform compliance: use App Store & Play Billing for in-app purchases; RevenueCat for entitlement management.
* Minimal trust surface: keys and credentials are never embedded in the client.

---

# 3. High-level architecture

```
[Flutter UI Layer]
  ├─ Presentation (Screens, Widgets)
  ├─ State Management (Riverpod)
  ├─ Engine Bridge (dart:ffi / Platform Channels)
  └─ Local DB & Cache (Hive/SQLite, Proxy Store)

[Native Media Engine (C++ / Rust)]
  ├─ Decoder (hardware decoders via VideoToolbox/MediaCodec; FFmpeg fallback)
  ├─ Proxy Manager (create/manage proxies)
  ├─ GPU Compositor (Metal / Vulkan/OpenGL ES)
  ├─ Audio Engine (mixing, ducking)
  ├─ Exporter (hardware encoders; FFmpeg fallback)
  └─ Deterministic Frame Scheduler + Job Queue

[Federated Services]
  ├─ Firebase (Auth, Firestore, Storage)
  ├─ RevenueCat (subscriptions & entitlements)
  └─ (Optional) Cloud Render / AI Workers (queued GPU jobs)
```

**Key design patterns**

* *Command Pattern* for undo/redo (store deltas).
* *Render Plan* as explicit, serializable object for exports.
* *Proxy-first editing* — proxy assets for interactive work; originals used in final render or cloud jobs.
* *Event-sourced change log* (local, versioned) to enable deterministic replay if needed.

---

# 4. Core components and responsibilities

This section contain responsibilities and design contract for each major module. Every module has a clear API, failure modes, and test expectations.

## 4.1 Flutter UI (Presentation + Interaction)

**Responsibilities**

* Provide gesture-first timeline editing UI.
* Present real-time preview frames via `Texture` binding to native compositor.
* Drive native engine commands (split, trim, apply effect, keyframe set).
* Maintain project manifest in sync with engine (write-through model).

**Rigor expectations**

* UI must be fully asynchronous: never block on heavy I/O or decoding.
* All manipulations produce immutable deltas appended to a local change log.
* Inputs validated before sending to the engine; invalid requests must be rejected with clear error codes.

## 4.2 Native Media Engine (C++ / Rust)

**Responsibilities**

* Low-latency decoding using hardware coders; fast proxy creation.
* Deterministic compositing pipeline (shader crates / Metal/Vulkan shaders).
* Audio mixing, sample-accurate timeline alignment.
* Exporter with hardware encoder integration and robust fallback to FFmpeg.
* Metadata & manifest validation (schema validation).

**Design contract**

* Expose a thin, documented C ABI suitable for `dart:ffi`.
* Job submission is asynchronous; engine provides job status streaming (progress, ETA, errors).
* Engine returns canonical checksums for rendered segments to enable CI-style validation.

## 4.3 Proxy Manager

**Responsibilities**

* Create device-optimized proxies on import (configurable resolutions).
* Maintain cache quota and LRU eviction (configurable per device).
* Map between original asset URIs and proxies in the manifest.

**Rigor**

* Proxies must be format-stable and checksum verifiable.
* Create proxies through hardware decode + re-encode paths when available to minimize CPU usage.

## 4.4 Exporter

**Responsibilities**

* Produce final render from a *Render Plan* (manifest + render options).
* Select hardware encoder if available; fall back to FFmpeg only for unsupported codecs or required features.
* Support chunking & resumable export (temporary segments) to reduce data loss on crash.
* Provide deterministic encoder parameters per profile.

**Rigor**

* Export must log a full render trace: frame timestamps, encoder parameters, bitrates, and any frame drops.

---

# 5. Data model & project manifest (summary)

We use a single source-of-truth project manifest (versioned JSON/Protobuf). The manifest is intentionally concise — it references assets (URIs), proxies, and contains the timeline and effect parameters.

**Core manifest elements (high level)**

```json
{
  "manifest_version": 1,
  "project_id": "uuid-v4",
  "metadata": { "title": "...", "author": "...", "created_at": "..."},
  "assets": [
    { "asset_id": "uuid", "type":"video", "uri":"file://...", "duration_ms": 12345, "checksum":"sha256:..." }
  ],
  "proxies": [
    { "asset_id": "...", "proxy_uri":"file://...", "resolution":"720p", "checksum":"..." }
  ],
  "timeline": {
    "tracks": [
      { "track_id":"t1", "type":"video", "clips":[
        { "clip_id":"c1", "asset_id":"...", "in": 0, "out": 30000, "transform": {...}, "effects":[ {...} ] }
      ]}
    ]
  },
  "render_settings": { "resolution": "1080p", "fps": 30, "codec": "h264", "bitrate_kbps": 8000 }
}
```

**Important notes**

* The manifest *does not* embed large media. It references them by URI and checksum.
* Each change to the manifest is appended to a local change log; commands are idempotent where possible.

---

# 6. Runtime flows (edit → preview → export)

## 6.1 Edit flow (example)

1. User imports clip.
2. Flutter instructs engine: `create_proxy(asset_uri, target_resolution)`.
3. Engine returns proxy URI and checksum.
4. Flutter updates manifest and UI with proxy thumbnail and waveform.
5. User trims clip; Flutter sends `update_clip(clip_id, new_in, new_out)`.
6. Engine updates internal timeline and prepares pre-decoded frames around playhead.

## 6.2 Preview flow

* For each scrub position: Flutter requests `render_frame(timestamp_ms, track_list)`.
* Engine returns a GPU texture handle or mapped buffer for display.
* Pre-fetch strategy: engine maintains a sliding window of decoded frames to cover anticipated scrubbing patterns.

## 6.3 Export flow

1. User requests export with `render_settings`.
2. Flutter serializes a *Render Plan* and submits to engine as an export job.
3. Engine performs full-res compositing, feeds frames to hardware encoder (or FFmpeg fallback), writes segment files.
4. Engine returns signed final artifact and a render trace (logs, checksums).
5. Flutter validates checksums and offers share options.

**Failure & retry**: Exports are chunked; partial results persist and engine supports resume on restart.

---

# 7. Export profiles, encoding strategy, and determinism

## Export profiles (examples)

* **Social Quick** — 1080x1920, 30fps, ~6 Mbps (fast)
* **Standard** — 1080p, 30/60fps, ~10–12 Mbps (balanced)
* **High** — 2K/4K, up to 60fps, 20–80 Mbps depending on HEVC/H.264

## Encoding policy

* Prefer hardware encoders (VideoToolbox / MediaCodec) with tuned parameters.
* When hardware is unavailable or unsupported for the required profile, use an on-device FFmpeg build optimized with platform-specific flags and tuned presets.
* Final export step is *deterministic*: encoder params are locked to a render profile version within the manifest.

## Determinism & traceability

* Every export produces a render trace: engine version, shader hashes, encoder profile, per-frame checksums.
* The trace is used to compare results during CI and to detect regressions.

---

# 8. Performance budgets & device strategy

**Target device classes**

* Class A: Flagship (8GB+ RAM) — full features, proxies at high res
* Class B: Mid (4–6GB) — most features, moderate proxy resolutions
* Class C: Low (2–3GB) — limited real-time effects, lower proxies

**Performance budgets (proxy-editing mode, target)**

* UI responsiveness: < 20ms input latency for basic gestures
* Scrub latency: frame ready within <= 150ms after seek for proxy resolution
* Memory: App must not hold > 30% of available RAM on device under normal usage; enforce per-device cache caps
* Export throughput: baseline 1080p export time ≤ real-time * 1.5 on Class B

**Adaptive behavior**

* Probe device capabilities at first run and select default proxy/resolution and active effects.
* If memory pressure is detected, throttle pre-decoding, reduce cached frames, and downgrade preview resolution.

---

# 9. Security, privacy & compliance

**Privacy-by-default**

* No non-essential data is uploaded without explicit consent.
* Media files remain local unless user initiates “backup” or “cloud render”.
* All personally-identifiable user data stored in Firestore is encrypted at rest and access-controlled.

**Authentication & entitlements**

* Firebase Auth for identity; RevenueCat for purchase entitlements.
* Entitlement tokens validated server-side where possible; offline grace tokens limited and revocable.

**Secrets & keys**

* No secrets in client. CI stores secrets in a secure secret manager. Service accounts rotated quarterly.

**Content safety**

* Explicit rules and checks for potentially harmful features (face-swap, deepface). Generative features must include user consent, watermarking, and opt-in policy.

**Compliance checklist**

* GDPR: data export & erasure endpoints.
* COPPA: age gating and parental consent for under-13 users.
* App Store guidelines: transparency on subscriptions and in-app purchases; proper handling of user data and media.

---

# 10. Subscription & monetization architecture

**Model**

* Free tier (Core editing, templates limited)
* Influencer tier (monthly/annual; removes watermark, unlocks influencer templates)
* Pro tier (monthly/annual; unlocks pro tools, higher export quality)
* Lifetime (one-time purchase via web; entitlement granted via RevenueCat)

**Flow**

* In-app purchases through App Store / Play Billing; RevenueCat serves as canonical entitlement layer.
* Web purchases: Stripe/Paddle checkout → server validates payment → grant entitlement via RevenueCat APIs.

**Edge cases**

* Refunds: RevenueCat webhooks trigger entitlement revocation and local enforcement.
* Device transfer/restore: RevenueCat restore flows cover cross-device entitlements.

---

# 11. Observability, telemetry & SLOs

**What to capture (minimum)**

* Crash stacks + breadcrumbs (Sentry / Crashlytics)
* Export job metrics (time, frames dropped, encoder used)
* Timeline interactions (first import, edits per session)
* Subscription funnel events (paywall shown, purchase, restore)
* Device capability probe & selected runtime profile

**SLOs**

* Export success rate: ≥ 98% on Class A/B devices
* UI crash rate: < 1% per active user-week
* Median export time for standard profile on mid-device: <= 1.5× real-time

**Privacy considerations**

* Telemetry is opt-out for sensitive data; aggregate metrics preferred.

---

# 12. Developer standards — code & architecture expectations

## 12.1 General

* Small, single-responsibility modules.
* Explicit interfaces (no hidden global state).
* All public APIs documented with purpose, inputs, outputs, and failure modes.
* Defensive programming: validate inputs and return typed errors, not exceptions.
* No silent failures: all recoverable failures logged with correlated request IDs.

## 12.2 Rust / C++ engine

* Memory safety first: RAII patterns, minimal raw pointer usage, rigorous ownership semantics.
* Threading model documented: which thread owns audio, which owns GPU, etc.
* Public FFI API stable and versioned: include `engine_api_version` in exports.

## 12.3 Flutter UI

* Widgets are presentation-only; business logic in Riverpod providers / use-cases.
* No heavy calculations on the UI isolate; compute in background isolates or native engine.
* Tests: 80% unit coverage for critical state code; widget tests cover core flows.

## 12.4 Naming & style

* Use explicit, domain-driven names (`RenderPlan`, `ClipHandle`, `ProxyDescriptor`) instead of generic ones.
* Follow language idioms and formatters (rustfmt, clang-format, dartfmt).

---

# 13. Testing strategy & CI/CD

**Test pyramid**

* Unit tests: business logic (Dart & engine logic in Rust/C++).
* Integration tests: engine ↔ UI integration via Dart FFI mocks and real-device tests.
* End-to-end: sample project exports validated on device farm.

**Automated gates**

* Lint + format
* Unit tests
* Binary size check (failure if threshold exceeded)
* Export smoke test pipeline: build artifact → run canonical render → validate checksums against golden artifact.

**CI**

* Use GitHub Actions for orchestrating builds; Codemagic / Bitrise for mobile builds + TestFlight uploads.
* Secrets stored in the CI secret store; artifacts published to secure S3 for QA.

---

# 14. Release checklist & App Store readiness

**Pre-release**

* Privacy policy & in-app consent flows implemented
* RevenueCat products mapped and tested on sandbox accounts
* App store metadata (screenshots, localized descriptions) prepared
* Export profiles validated end-to-end

**Submission**

* Provide review notes explaining subscription behavior, any background tasks, and why certain permissions are required (camera, microphone, photo library).
* Include deterministic render test that reviewers can run if requested.

**Post-launch**

* Staged rollout (5% → 25% → 100%)
* Monitor telemetry for regressions for the first 72 hours
* Prepare hotfix channel for critical bugs

---

# 15. Roadmap

 Key milestones:

1. Product spec & architecture contracts (this doc + ADRs)
2. Dev environment & repo scaffold
3. POC: Flutter ↔ Native bridge
4. Core engine: decode, proxy, cache
5. GPU compositor & shaders
6. Flutter timeline editor & inspector
7. Production exporter & background render
8. RevenueCat, Firebase, templates & onboarding
9. Device-farm QA & perf optimization
10. Submission & staged rollout (MVP live)
    11–15: Marketplace, cloud renders, AI features, scaling, growth

---

# 16. Appendix — artifacts & document index

* `docs/architecture.md` — Detailed architecture diagrams & ADRs.
* `docs/project-plan.md` — Full 15-step plan and acceptance criteria.
* `docs/security.md` — Security & compliance playbook, data retention policy.
* `docs/api/` — Native engine API (C ABI), RenderPlan schema, error codes.
* `design/` — Figma links & component library (internal only).
* `ci/` — CI workflows: build/test/release pipelines.
* `scripts/` — Build & maintenance scripts (FFmpeg builds, engine packaging).
* `tests/` — Canonical render projects, device farm fixtures.

---

# Final notes — tone & expectations

* Lots of amazing things will be here.....
