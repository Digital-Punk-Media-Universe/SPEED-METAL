# Technology stack

| Layer | Technology | Role |
|:---|:---|:---|
| Application | Swift, SwiftUI, AppKit | macOS application and native workstation integration |
| Interface | WebKit, HTML, CSS, JavaScript | Workstation interface; not the production viewport renderer |
| Graphics | Metal, MetalKit | Native GPU rendering and presentation |
| Shading | Metal Shading Language | Procedural materials, scene contributions, and GPU effects |
| Computation | Swift and SIMD | Typed graph evaluation, spatial math, and procedural geometry |
| Build and tests | Swift Package Manager, XCTest | Build, domain tests, and native Metal tests |

The implementation package declares macOS 14 as its minimum platform and has
no declared third-party package dependencies. MSL is bundled as source and
compiled at runtime, enabling editable shaders and actual compiler
diagnostics.

## Why these choices?

Native Metal provides direct access to GPU command submission, resources,
shaders, and presentation on macOS. Swift provides a common language for the
domain, graph execution, test suite, and platform integration. The WebKit
interface and Metal viewport have different responsibilities; browser
previews do not constitute native rendering evidence.

**Scope:** This showcase contains descriptions only. It is not a distributable
app, buildable SDK, or claim of compatibility across all macOS devices.
