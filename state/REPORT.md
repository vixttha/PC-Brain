# Code Stack · PC-Brain

Source commit `b5abb641336530ffe4e62833374e6007025021fb` · package v0.0.3.4 · inherited engine v0.0.3

## Observed stack

**Languages**

- None classified

**Formats**

- Markdown · 1 tracked files

- **.** · no classified sources
- **dashboard** · no classified sources
- CI definitions observed · 0
- Files requiring classification review · 0

## Language recommendations

| Component and role | Language | Verdict | Why | Benefit | Cost or validation needed |
| --- | --- | --- | --- | --- | --- |
| . · Command-line tooling | [Python](https://docs.python.org/3/tutorial/) | **adopt** | Candidate for the stated requirement. Confirm runtime, deployment and compatibility in a small pilot. Goal · Rust JSON-first CLI and native distribution on Windows Linux macOS. | A standard library and an existing Python codebase can cover scripting, CLIs and services without another toolchain. | Deployments need a compatible interpreter and dependency environment. Measure CPU-heavy work on the target workload. |
| . · Command-line tooling | [Go](https://go.dev/ref/mod) | **defer** | Consider if a stated requirement gives this runtime a concrete advantage over the baseline. Goal · Rust JSON-first CLI and native distribution on Windows Linux macOS. | A compiled toolchain and module manifests fit standalone command-line tools and services. | A second toolchain adds build and release work. Existing host integrations may need adapters. |
| . · Command-line tooling | [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction) | **defer** | Consider if a stated requirement gives this runtime a concrete advantage over the baseline. Goal · Rust JSON-first CLI and native distribution on Windows Linux macOS. | Runs in web browsers and can share code with JavaScript tooling. | Plain JavaScript needs separate checks or annotations to catch type errors before execution. |
| . · Command-line tooling | [Rust](https://doc.rust-lang.org/cargo/reference/manifest.html) | **defer** | Consider if a stated requirement gives this runtime a concrete advantage over the baseline. Goal · Rust JSON-first CLI and native distribution on Windows Linux macOS. | Cargo provides a standard build and package workflow for native tools and libraries. | Native interop adds ABI, packaging and platform testing work. End-to-end speedup depends on the measured workload. |
| . · Command-line tooling | [TypeScript](https://www.typescriptlang.org/docs/handbook/intro.html) | **defer** | Consider if a stated requirement gives this runtime a concrete advantage over the baseline. Goal · Rust JSON-first CLI and native distribution on Windows Linux macOS. | Checks JavaScript contracts statically and fits existing JavaScript tooling. | Adds a type-checking and build configuration surface. Runtime boundary validation still matters. |
| . · Native library or measured CPU kernel | [C++](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-selected Rust canonical mechanical engine and embeddable library; no mandatory LLM or Python runtime. | Can integrate existing native libraries through a compiled toolchain. | Native builds, memory ownership and platform-specific distribution add maintenance. |
| . · Native library or measured CPU kernel | [Cython](https://docs.cython.org/en/latest/src/quickstart/overview.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-selected Rust canonical mechanical engine and embeddable library; no mandatory LLM or Python runtime. | Can compile a narrow Python-compatible kernel with optional static types. | Adds compiled artifacts and platform-specific distribution. Profile before adopting. |
| . · Native library or measured CPU kernel | [Rust](https://doc.rust-lang.org/cargo/reference/manifest.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-selected Rust canonical mechanical engine and embeddable library; no mandatory LLM or Python runtime. | Cargo provides a standard build and package workflow for native tools and libraries. | Native interop adds ABI, packaging and platform testing work. End-to-end speedup depends on the measured workload. |
| dashboard · Browser application | [TypeScript](https://www.typescriptlang.org/docs/handbook/intro.html) | **adopt** | Candidate for the stated requirement. Confirm runtime, deployment and compatibility in a small pilot. Goal · Future TypeScript dashboard; deferred beyond v0.0.1. | Checks JavaScript contracts statically and fits existing JavaScript tooling. | Adds a type-checking and build configuration surface. Runtime boundary validation still matters. |
| dashboard · Browser application | [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction) | **defer** | Consider if a stated requirement gives this runtime a concrete advantage over the baseline. Goal · Future TypeScript dashboard; deferred beyond v0.0.1. | Runs in web browsers and can share code with JavaScript tooling. | Plain JavaScript needs separate checks or annotations to catch type errors before execution. |

Profiles screened out by component role · C#, Java, Kotlin, PHP, Ruby, Swift

## Refresh and owner decisions

Comparison · initial
Changed tracked paths · 0
Recommendations to revisit · 0

- . · Go · defer · current · Retained qualification alternative, not production dependency.
- . · Rust · adopt · current · Same canonical Rust engine; owner architecture lock.
- . · Rust · adopt · current · Owner architecture lock PCB-STACK-001; qualification pending.
- dashboard · TypeScript · adopt · current · Owner-approved future dashboard language; implementation deferred.

## Technology discovery

Static findings; installed and runtime versions are unknown.

| Technology | Category | Component | Scope | Evidence |
| --- | --- | --- | --- | --- |
| format:markdown | data&#95;format | . | not applicable | observed · README.md · inherited-formats |

### Coverage

- programming&#95;language · supported · inventory
- framework · supported · python, javascript, rust, go
- runtime · supported · python, javascript, rust, go
- library · supported · python, javascript, rust, go
- database · reserved · no detector
- application&#95;engine · supported · godot, unity, blender
- data&#95;format · supported · inventory
- build&#95;system · supported · manifest, python, javascript, rust, go, tooling
- communication&#95;protocol · reserved · no detector
- development&#95;tooling · supported · python, javascript, rust, go, ci, tooling
- deployment&#95;technology · supported · tooling

### Diagnostics

- None reported within supported scope

### Discovery limitations

- Static pinned source signals only; runtime and installed versions unknown.
- Direct supported declarations only; no transitive or lockfile resolution.
- Unmatched packages have unknown classification; reserved categories have no detectors.
- Inherited ownership and component conventions are bounded; presence is not proof of use.
- Names and version constraints use bounded grammar; do not place secrets in names or paths.
- Limits: 256 KiB per manifest, 32 levels, 16384 nodes, 2048 manifests, 16384 observations, 2048 diagnostics.

## Component intelligence

Static architecture only; runtime connections unresolved.

Coverage: partial

### Component .

- Status: mixed; root fallback: True
- Inherited component: True
- Runtime verified: False
- Boundary: goal · goal . / cli
- Boundary: goal · goal . / native
- Role: cli · functional · planned · goal . / cli
- Role: native · ecosystem · planned · goal . / native
- Technology: format:markdown · scope not specified · category data&#95;format · data-format · runtime verified False
  - Evidence: observed · README.md · inherited-formats · blob 67b5d58dd41d591f47b3c2c8fdfb2cfa387afd71 · source b5abb641336530ffe4e62833374e6007025021fb

### Component dashboard

- Status: planned-only; root fallback: False
- Inherited component: True
- Runtime verified: False
- Boundary: goal · goal dashboard / browser
- Role: browser · functional · planned · goal dashboard / browser

### Static relationships

- technology-association: . · format:markdown · scope not specified

### Shared technologies

- None within retained scope.

### Architecture diagnostics

- unresolved-functional-responsibility · . · not specified
- unresolved-functional-responsibility · dashboard · not specified

### Architecture coverage and limitations

- Limited: False
- Association units: 10
- programming&#95;language · supported · inventory
- framework · supported · python, javascript, rust, go
- runtime · supported · python, javascript, rust, go
- library · supported · python, javascript, rust, go
- database · reserved · no detector
- application&#95;engine · supported · godot, unity, blender
- data&#95;format · supported · inventory
- build&#95;system · supported · manifest, python, javascript, rust, go, tooling
- communication&#95;protocol · reserved · no detector
- development&#95;tooling · supported · python, javascript, rust, go, ci, tooling
- deployment&#95;technology · supported · tooling
- Static source and declared goals only; no runtime dependency, communication, compatibility or actual use verified.
- Inherited component ownership is a path convention, not a verified architectural boundary; goal roots may influence ownership.
- Shared identities and containment are static associations, not dependency edges.
- Unknown or unsupported responsibilities remain unresolved; partial coverage is not evidence of absence.
- New output omits unsafe paths and arbitrary goal text; inspect the inherited goal record for its requirement.
- Limits: 2048 profiles, 16384 architecture association units (including evidence and index memberships), 2048 diagnostics.

## Evidence limits

This report uses tracked source, manifest signals and a bundled comparison catalog. A CI definition shows intended coverage. Runtime, performance and platform claims require separate validation.
The linked primary documentation is catalog evidence. This run did not fetch the links or execute target code.
