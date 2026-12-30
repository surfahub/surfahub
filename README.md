# Vladislav Tugolukov

**Senior Software Engineer · iOS & macOS | Swift, SwiftUI, UIKit, AppKit**

Austin, Texas · Open to senior native-platform engineering roles · [LinkedIn](https://www.linkedin.com/in/surfa/)

I build native applications that people rely on. I spent nearly five years working on internal enterprise applications at Apple through Red Oak Technologies, modernizing existing software without disrupting the people using it.

## Featured projects

### [CadenceRunner](https://github.com/surfahub/CadenceRunner)

A native running metronome for iPhone, iPad and Apple Watch, with a macOS demo.

<p>
  <a href="https://github.com/surfahub/CadenceRunner"><img src="https://raw.githubusercontent.com/surfahub/CadenceRunner/main/Documentation/Screenshots/iPhone.png" width="150" alt="CadenceRunner on iPhone"></a>
  <a href="https://github.com/surfahub/CadenceRunner"><img src="https://raw.githubusercontent.com/surfahub/CadenceRunner/main/Documentation/Screenshots/Watch.png" width="140" alt="CadenceRunner on Apple Watch"></a>
</p>

- SwiftUI, AVAudioEngine, WidgetKit and native media controls.
- Audio-clock scheduling, state isolation, background audio configuration and independent watchOS app.
- Reusable custom `@BoundedInt` property wrapper for BPM and click-volume limits; projected range drives the control, with isolated preferences and non-restarting audio gain updates.
- Updated Mac suite: seven XCTest cases passed; iOS/watchOS simulator products and UI-test target compiled. Baseline iPhone UI test and unsigned archive passed; real audio routes, new UI and distribution remain unverified.

[Architecture & source](https://github.com/surfahub/CadenceRunner#readme) · [Verification results](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Verification.md) · [Release checklist](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Release.md)

### [AuthFlow](https://github.com/surfahub/AuthFlow)

A standalone native iOS demonstration of cancellation-safe async session ownership in Swift 6.

<p><a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/signed-out.png" width="150" alt="AuthFlow sign-in demo"></a> <a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/authenticated.png" width="150" alt="AuthFlow authenticated demo session"></a></p>

- SwiftUI with a native UIKit secure-input adapter, strict concurrency and dependency injection.
- Deterministic tests reproduce a superseded request completing late; only the current request can change session state.
- Native accessibility labels and count-only value for secure input, named progress and error states; tested via UIKit properties and simulator accessibility queries.
- Optional Keychain CRUD exercise for a fixed fictional marker, isolated from sign-in; fake-storage tests passed, actual Security.framework CRUD unverified due to simulator entitlement denial.
- Nine hosted unit tests and four actual iPhone simulator UI tests passed; one real-Keychain integration test skipped. VoiceOver navigation, large-text layout and updated archive remain unverified. Local synthetic service, not production authentication.

[Architecture decisions](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Architecture.md) · [Verification results](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Verification.md)

### [Places · Field Notes](https://github.com/surfahub/Places)

A native iPhone and iPad place-discovery demo, with MapKit search and an independent offline field guide.

<p><a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/explore.png" width="150" alt="Places Explore field guide"></a> <a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/saved.png" width="150" alt="Places local saved collection"></a></p>

- Swift 6, SwiftUI, MapKit and SwiftData; adaptive iPad layout.
- Latest-query-wins search, controlled cancellation tests, and offline persistence of independent demo fixtures. Live search results stay transient.
- Opt-in Demo-only debounced search; per-edit request identity protects against A→B→A stale results and failures. Live remains explicit submit-only.
- Updated hosted iPhone simulator suite: 15 tests passed. Baseline four iPhone UI tests and unsigned Release archive passed before the feature; new UI interactions, external live search and physical devices remain unverified.

[Architecture decisions](https://github.com/surfahub/Places/blob/main/Documentation/Architecture.md) · [Verification results](https://github.com/surfahub/Places/blob/main/Documentation/Verification.md)

### [CreatorFlow](https://github.com/surfahub/CreatorFlow)

A native editorial planning workspace for creators on iPhone, iPad and macOS. Plan Posts, Reels and Stories, organize preparation, and manually record publication without connecting social accounts.

<p><a href="https://github.com/surfahub/CreatorFlow"><img src="https://raw.githubusercontent.com/surfahub/CreatorFlow/7a9f7a1430d23f6c8e51c1451d3b6f0e779cee2e/Documentation/Screenshots/planner.png" width="150" alt="CreatorFlow editorial calendar"></a> <a href="https://github.com/surfahub/CreatorFlow"><img src="https://raw.githubusercontent.com/surfahub/CreatorFlow/7a9f7a1430d23f6c8e51c1451d3b6f0e779cee2e/Documentation/Screenshots/detail.png" width="150" alt="CreatorFlow editorial preparation detail"></a></p>

- Swift 6, SwiftUI and SwiftData; native macOS target with an adaptive three-column workspace.
- Explicit workflow rules, durable identity and transactional rollback; rescheduling preserves a ready draft across a disk-store reopen.
- Shared app-local schedule stage preference using Observation, environment injection and binding; stable selection identity and isolated defaults tests.
- Native App Intent and App Shortcuts metadata for an explicit upcoming-content count; foreground and local authentication requested, with no draft contents or writes.
- Updated macOS hosted suite: 16 passed, including direct intent tests; iOS app and test targets compiled. Actual Shortcuts/Siri invocation, OS authentication, updated UI and distribution are unverified.

[Architecture decisions](https://github.com/surfahub/CreatorFlow/blob/main/Documentation/Architecture.md) · [Verification results](https://github.com/surfahub/CreatorFlow/blob/main/Documentation/Verification.md)

### [AssetWorkbench](https://github.com/surfahub/AssetWorkbench)

A native macOS interoperability lab: an AppKit `NSTableView` inside a SwiftUI catalog and metadata inspector, using synthetic media records. Stable UUID selections survive sorting and filtering; main-actor coordination avoids delegate feedback. An AVFoundation extension generates a silent synthetic clip and extracts a real thumbnail; operation IDs protect the preview from canceled or superseded selections. Eight tests passed, including actual AppKit delegate events and offline video encoding, thumbnail extraction and cancellation cleanup. Full window interaction and in-flight AVFoundation cancellation remain unverified. OSSignposter instrumentation and an opt-in benchmark report five real synthetic preview samples (median 63.915 ms on M4 Pro in Debug); no Instruments trace or optimization claim.

[Architecture & verification](https://github.com/surfahub/AssetWorkbench/blob/main/Verification.md) · [Performance methodology](https://github.com/surfahub/AssetWorkbench/blob/main/Performance.md)

## Swift systems & backend

### [CreatorFlow API](https://github.com/surfahub/CreatorFlowAPI)

An independent Vapor REST API lab for fictional editorial plans: Swift 6, typed input validation, actor-isolated in-memory storage, pagination, and revision-checked writes. Four automated tests and fourteen actual local HTTP checks passed on macOS; no deployment or durable storage is claimed.

[Architecture & verification](https://github.com/surfahub/CreatorFlowAPI/blob/main/docs/design-and-verification.md)

### [SyncLab](https://github.com/surfahub/SyncLab)

A Swift 6 offline-first synchronization lab: atomic JSON outbox, idempotency receipts, lost-acknowledgment replay, explicit revision conflicts and bounded retries. Eight deterministic tests and CLI verification passed; a simulated retry retained exactly one authority write. The authority is in-process and in-memory, not a deployed or multi-device backend.

[Verification](https://github.com/surfahub/SyncLab/blob/main/Verification.md)

### [DownloadEngine](https://github.com/surfahub/DownloadEngine)

A reusable Swift 6 SDK lab for bounded concurrent downloads: structured task groups, stable input ordering, typed partial failures and cooperative cancellation. A real URLSession transport enforces payload limits, MIME and status checks, and refuses redirects. Five Swift Testing cases and seven actual loopback HTTP checks passed; public HTTPS, timeout and live cancellation behavior remain unverified.

[SDK and verification](https://github.com/surfahub/DownloadEngine/blob/main/Verification.md)

## Applied AI labs

### [AgentHarness](https://github.com/surfahub/AgentHarness)

A small offline Python agent simulator demonstrating typed tool dispatch, exact human approval, bounded execution, exclusive artifact creation, and structured traces. All 14 deterministic tests passed locally; no live model or external action is included.

[Architecture](https://github.com/surfahub/AgentHarness/blob/main/docs/architecture.md) · [Evaluations](https://github.com/surfahub/AgentHarness/blob/main/docs/evaluation.md)

### [BriefAI](https://github.com/surfahub/BriefAI)

A native macOS SwiftUI experiment with Apple's on-device Foundation Models: guided structured generation, model availability, validated domain output, explicit prewritten fallback, and cancellation-safe presentation state. Six Swift Testing cases passed, and a real on-device synthetic-note inference was verified. The GUI compiles; interactive UI testing is pending.

[Verification and scope](https://github.com/surfahub/BriefAI/blob/main/docs/verification.md) · [Actual synthetic result](https://github.com/surfahub/BriefAI/blob/main/docs/live-probe.txt)

## Learning resource

[Swift Interview Practice](https://surfahub.github.io/swift-interview-practice/) · [Source and verification](https://github.com/surfahub/swift-interview-practice)

An interactive, documentation-based collection of original Swift and Apple-platform practice questions. The current edition includes 27 reviewed scenarios with references, explicit verification limits and browser-local study marks.

## Engineering focus

| Area | Focus |
| --- | --- |
| Native platforms | iOS, iPadOS, macOS, SwiftUI, UIKit, AppKit, Objective-C |
| Architecture | Modular design, dependency injection, legacy modernization |
| Reliability | Swift concurrency, lifecycle, cancellation, automated testing |
| Emerging focus | Applied AI, agentic development workflows, tool integration and evals |

I'm building out my public portfolio with small, testable native projects and independently reproducible experiments. Proprietary work is not shared here.

[Connect on LinkedIn](https://www.linkedin.com/in/surfa/)
