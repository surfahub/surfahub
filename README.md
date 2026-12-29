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
- Four core XCTest cases and one iPhone simulator UI test passed; unsigned Release archive built. Physical device and distribution verification remain in progress.

[Architecture & source](https://github.com/surfahub/CadenceRunner#readme) · [Verification results](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Verification.md) · [Release checklist](https://github.com/surfahub/CadenceRunner/blob/main/Documentation/Release.md)

### [AuthFlow](https://github.com/surfahub/AuthFlow)

A standalone native iOS demonstration of cancellation-safe async session ownership in Swift 6.

<p><a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/signed-out.png" width="150" alt="AuthFlow sign-in demo"></a> <a href="https://github.com/surfahub/AuthFlow"><img src="https://raw.githubusercontent.com/surfahub/AuthFlow/main/Documentation/Screenshots/authenticated.png" width="150" alt="AuthFlow authenticated demo session"></a></p>

- SwiftUI with a native UIKit secure-input adapter, strict concurrency and dependency injection.
- Deterministic tests reproduce a superseded request completing late; only the current request can change session state.
- Seven core unit tests and two iPhone simulator UI tests passed; unsigned Release archive built. Uses a local synthetic service, not production authentication.

[Architecture decisions](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Architecture.md) · [Verification results](https://github.com/surfahub/AuthFlow/blob/main/Documentation/Verification.md)

### [Places · Field Notes](https://github.com/surfahub/Places)

A native iPhone and iPad place-discovery demo, with MapKit search and an independent offline field guide.

<p><a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/explore.png" width="150" alt="Places Explore field guide"></a> <a href="https://github.com/surfahub/Places"><img src="https://raw.githubusercontent.com/surfahub/Places/179307de94d7acb0c28fc60cb136cefd96dddbdb/Documentation/Screenshots/saved.png" width="150" alt="Places local saved collection"></a></p>

- Swift 6, SwiftUI, MapKit and SwiftData; adaptive iPad layout.
- Latest-query-wins search, controlled cancellation tests, and offline persistence of independent demo fixtures. Live search results stay transient.
- Nine app-hosted XCTest cases and four iPhone simulator UI tests passed; unsigned Release archive built. External live search and physical device checks are not yet verified.

[Architecture decisions](https://github.com/surfahub/Places/blob/main/Documentation/Architecture.md) · [Verification results](https://github.com/surfahub/Places/blob/main/Documentation/Verification.md)

## Engineering focus

| Area | Focus |
| --- | --- |
| Native platforms | iOS, iPadOS, macOS, SwiftUI, UIKit, AppKit, Objective-C |
| Architecture | Modular design, dependency injection, legacy modernization |
| Reliability | Swift concurrency, lifecycle, cancellation, automated testing |
| Emerging focus | Applied AI, agentic development workflows, tool integration and evals |

I'm building out my public portfolio with small, testable native projects and independently reproducible experiments. Proprietary work is not shared here.

[Connect on LinkedIn](https://www.linkedin.com/in/surfa/)
