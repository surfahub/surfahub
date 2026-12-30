# Vladislav Tugolukov

**Senior Software Engineer · iOS & macOS · Swift, SwiftUI, UIKit, AppKit**

Austin, Texas · Open to senior native-platform engineering roles · [LinkedIn](https://www.linkedin.com/in/surfa/)

I build native applications that people rely on. I spent nearly five years working on internal enterprise applications at Apple through Red Oak Technologies, modernizing existing software without disrupting the people using it.

The projects below are personal, AI-assisted engineering labs with source, architecture decisions and reproducible verification. They do not contain proprietary client work or claim production deployment.

## Engineering at a glance

| Focus | Where to look |
| --- | --- |
| Native platforms, Watch, audio | [CadenceRunner](https://github.com/surfahub/CadenceRunner) |
| SwiftUI ↔ UIKit, async session ownership, accessibility | [AuthFlow](https://github.com/surfahub/AuthFlow) |
| MapKit, SwiftData, cancellation, adaptive layouts | [Places](https://github.com/surfahub/Places) |
| SwiftUI across iOS and macOS, local persistence, App Intents | [CreatorFlow](https://github.com/surfahub/CreatorFlow) |
| AppKit ↔ SwiftUI, AVFoundation, measurement | [AssetWorkbench](https://github.com/surfahub/AssetWorkbench) |
| Structured concurrency, reusable SDK, URLSession, CI | [DownloadEngine](https://github.com/surfahub/DownloadEngine) · [Successful CI run](https://github.com/surfahub/DownloadEngine/actions/runs/52795009921) |
| Server-side Swift, revision checks, offline sync | [CreatorFlow API](https://github.com/surfahub/CreatorFlowAPI) · [SyncLab](https://github.com/surfahub/SyncLab) |
| Applied AI, structured output, tool policies and evals | [BriefAI](https://github.com/surfahub/BriefAI) · [AgentHarness](https://github.com/surfahub/AgentHarness) |

## Native app portfolio

### [CadenceRunner](https://github.com/surfahub/CadenceRunner) — running metronome

<p>
  <a href="https://github.com/surfahub/CadenceRunner"><img src="https://raw.githubusercontent.com/surfahub/CadenceRunner/main/Documentation/Screenshots/iPhone.png" width="150" alt="CadenceRunner on iPhone"></a>
  <a href="https://github.com/surfahub/CadenceRunner"><img src="https://raw.githubusercontent.com/surfahub/CadenceRunner/main/Documentation/Screenshots/Watch.png" width="140" alt="CadenceRunner on Apple Watch"></a>
</p>

SwiftUI, AVAudioEngine, WidgetKit, runtime tempo and a reusable `@BoundedInt` property wrapper. Audio-clock scheduling and independent watchOS app. **Verified:** seven native Mac XCTest cases; generic iOS/watchOS products compiled. Baseline iPhone UI test and unsigned archive passed; real audio routes and distribution pending.

[Verification](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Verification.md) · [Release checklist](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Release.md)

### [AuthFlow](https://github.com/surfahub/AuthFlow) — cancellation-safe demo sign-in

<p><a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/signed-out.png" width="150" alt="AuthFlow sign-in demo"></a> <a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/authenticated.png" width="150" alt="AuthFlow authenticated demo session"></a></p>

Swift 6, native UIKit secure-input bridge, injection, latest-request ownership and accessibility queries. Optional synthetic Keychain lab is separate from sign-in. **Verified:** nine hosted unit tests and four iPhone UI tests passed; real Keychain integration skipped due to simulator entitlement denial. No production authentication or actual VoiceOver navigation claim.

[Architecture](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Architecture.md) · [Verification](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Verification.md)

### [Places · Field Notes](https://github.com/surfahub/Places) — place discovery

<p><a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/explore.png" width="150" alt="Places Explore field guide"></a> <a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/saved.png" width="150" alt="Places local saved collection"></a></p>

MapKit, SwiftData, offline demo fixtures, adaptive iPad layout and cancellable, latest-query-wins search. Live MapKit results stay transient. **Verified:** 15 hosted iPhone simulator tests; baseline four UI tests and unsigned archive. Latest UI interactions and live external search pending.

[Architecture](https://github.com/surfahub/Places/blob/main/Documentation/Architecture.md) · [Verification](https://github.com/surfahub/Places/blob/main/Documentation/Verification.md)

### [CreatorFlow](https://github.com/surfahub/CreatorFlow) — editorial planning

<p><a href="https://github.com/surfahub/CreatorFlow"><img src="https://raw.githubusercontent.com/surfahub/CreatorFlow/7a9f7a1430d23f6c8e51c1451d3b6f0e779cee2e/Documentation/Screenshots/planner.png" width="150" alt="CreatorFlow editorial calendar"></a> <a href="https://github.com/surfahub/CreatorFlow"><img src="https://raw.githubusercontent.com/surfahub/CreatorFlow/7a9f7a1430d23f6c8e51c1451d3b6f0e779cee2e/Documentation/Screenshots/detail.png" width="150" alt="CreatorFlow editorial preparation detail"></a></p>

Native iPhone, iPad and Mac editorial workspace. SwiftData transactions, stable identity, Observation-based preferences and a typed schedule-count App Intent. **Verified:** 16 hosted Mac tests, iOS app/test builds, extracted App Intents metadata. Actual system Shortcuts/Siri invocation and authentication are unverified. No social account integration.

[Architecture](https://github.com/surfahub/CreatorFlow/blob/main/Documentation/Architecture.md) · [Verification](https://github.com/surfahub/CreatorFlow/blob/main/Documentation/Verification.md)

### [AssetWorkbench](https://github.com/surfahub/AssetWorkbench) — native macOS media lab

AppKit `NSTableView` inside SwiftUI, stable selection, AVFoundation synthetic clip encoding and thumbnail extraction, stale-result protection and OSSignposter instrumentation. **Verified:** eight correctness tests, including actual AppKit delegate events and offline media extraction; five measured synthetic preview samples (63.915 ms median on M4 Pro, Debug). No production performance or Instruments trace claim.

[Verification](https://github.com/surfahub/AssetWorkbench/blob/main/Verification.md) · [Performance methodology](https://github.com/surfahub/AssetWorkbench/blob/main/Performance.md)

*Screenshots show verified historical simulator builds with synthetic sample data. See individual projects for current test coverage and pending manual checks.*

## Swift systems & backend

- **[DownloadEngine](https://github.com/surfahub/DownloadEngine)** — reusable bounded task-group SDK, cancellation, stable ordering, typed failures, real URLSession byte/MIME/status validation. Five tests and seven loopback HTTP checks; [hosted macOS CI passed](https://github.com/surfahub/DownloadEngine/actions/runs/52795009921). Public HTTPS, live cancellation and timeouts not runtime-tested.
- **[CreatorFlow API](https://github.com/surfahub/CreatorFlowAPI)** — Vapor REST API, typed input validation, actor-isolated storage, pagination and optimistic revision checks. Four tests and 14 actual local HTTP checks; in-memory, not deployed.
- **[SyncLab](https://github.com/surfahub/SyncLab)** — atomic JSON outbox, retry/idempotency, lost-ack replay and explicit revision conflicts. Eight tests and CLI verification; simulated in-process authority, not multi-device sync.

## Applied AI labs

- **[BriefAI](https://github.com/surfahub/BriefAI)** — macOS SwiftUI experiment with on-device Foundation Models, guided structured generation, validation, fallback and cancellation-safe presentation. Six tests and one verified real synthetic-note inference; GUI interaction pending.
- **[AgentHarness](https://github.com/surfahub/AgentHarness)** — offline Python scripted agent simulator with typed tools, exact human approval, bounded execution and structured traces. Fourteen deterministic tests; no live model or external action.

## Learning resource

**[Swift Interview Practice](https://surfahub.github.io/swift-interview-practice/)** · [Source](https://github.com/surfahub/swift-interview-practice) — 27 original reviewed scenarios with documentation references, verification limits and browser-local study marks.

[Connect on LinkedIn](https://www.linkedin.com/in/surfa/)
