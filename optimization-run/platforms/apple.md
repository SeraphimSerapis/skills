# Apple platform guide (iOS and macOS)

Always read **Host** first, then read only the section matching your assigned lane. Repo `AGENTS.md` and project configuration take precedence.

## Host

- Cap parallel `xcodebuild` jobs at 2 concurrent builds and simulator execution at 1 booted simulator at a time unless the repo configures isolated parallel destinations.
- In parallel worktrees, compile-check without booting simulators:
  - iOS: `xcodebuild build-for-testing -destination 'generic/platform=iOS Simulator' -derivedDataPath <temp>/derived-<worker>`
  - macOS: `xcodebuild build-for-testing -destination 'generic/platform=macOS' -derivedDataPath <temp>/derived-<worker>`
  - SwiftPM packages: `swift build --build-tests`
- Defer the 2 back-to-back full simulator/test runs to the final gate on the merged branch.
- Shut down only simulator UDIDs you booted yourself.
- Place logs and temporary DerivedData outside tracked paths (or under verified gitignored directories) and remove them when done. Redirect `xcodebuild` output to a log file and inspect `.xcresult` build results rather than relying on grep alone so repository compiler warnings stay at zero.

## Resources

- **CPU and battery wakeups:** audit `MainActor` blocking work, excessive SwiftUI view invalidations, task leaks, periodic timers, `addPeriodicTimeObserver` intervals, polling loops (`while !Task.isCancelled` with `Task.sleep`), Bonjour/mDNS discovery, and network/location monitors. Slow or pause background work when inactive or obscured, and restore tight cadence on foreground return or imminent deadlines.
- **NAND / SSD write amplification:** audit hot-path JSON/plist/SwiftData/Core Data writes, `UserDefaults` churn, and cache `mtime` touches. Batch or debounce background writes while keeping synchronous flushes on user mutations, pause/stop, reset, delete, and background entry (the last guaranteed flush point before suspension). Track dirty state so clean flushes perform zero writes, skip `removeItem` on cache misses, and remember created directories so hot paths skip repeated `createDirectory` calls.
- **RAM and Jetsam risk:** bound `NSCache` (`countLimit`, `totalCostLimit`) and URL caches, downsample images with `ImageIO` thumbnail APIs off the main actor, and evict decoded bitmaps and URL caches on memory warnings and background entry during long idle or audio sessions.
- **Network and sockets:** pause foreground polling when inactive, respect cellular/constrained `URLSession` flags, and bound socket/connection pools with guaranteed descriptor cleanup on stop or timeout.
- **Measurement and invariants:** use `XCTCPUMetric`, `XCTMemoryMetric`, and `XCTStorageMetric` inside `measure(metrics:)` when benchmarks exist (note that simulator energy is not device energy). Every throttling or eviction change must test the preserved durability or accuracy invariant.

## Fuzz

- Audit force-unwraps (`!`), `try!`, `fatalError`, `precondition`, unchecked subscripts, and float-to-integer conversions (`Int(double)`, `Int64(double)`). In Swift, `max(.nan, 0)` returns `.nan` (order-dependent; `max(0, .nan)` returns `0`, so use `Double.maximum` or explicit `.isFinite` guards), and `Double(Int.max)` rounds up to `2^63`, which traps when converted back to `Int`.
- Check `Array.sort` comparators for `NaN` (breaks strict weak ordering), C-string APIs (such as `inet_pton`) for embedded NUL bytes, percent-encoding with `URL(string:encodingInvalidCharacters: false)`, ASCII protocol/DNS labels over `.utf8` bytes rather than `Character` graphemes, and file-path joins for `../` or absolute traversal.
- Write a fast deterministic seeded PRNG (`SplitMix64`) test suite targeting pure decoders, date/timeline math, wire framing, deep links, path validators, and corrupt media headers. Run filesystem fuzzing strictly under a unique temp root, and avoid iterating `Set`/`Dictionary` in assertions (or set `SWIFT_DETERMINISTIC_HASHING=1`).

## Dead code

- Use compiler index data or Periphery (only if already installed; do not install globally without approval) plus full-repo search across app, extension, widget, test, and script directories.
- Preserve runtime-wired, compatibility, and deferred code: `#if canImport(...)` branches, `#if DEBUG` demo/screenshot flags documented in design docs, `AppIntents`/`Shortcuts`, `WidgetKit`, deferred entitlement delegates (for example CarPlay), `Info.plist`/entitlements references, `@objc` selectors, active localization keys, and persisted-format compatibility (SwiftData/Core Data schema versions and migration stages, legacy `Codable` keys, enum cases, and migration `UserDefaults` keys).
- After deleting UI code, sync String Catalogs (`.xcstrings`) and verify translation coverage so stale keys are cleaned up without failing strict localization checks.

## Flakes

- Replace bare `Task.sleep`, `Thread.sleep`, `usleep`, and wall-clock `Date()` deadlines with deterministic signals/gates, injected clocks, or `ContinuousClock` polling with short intervals.
- Isolate tests with ephemeral `UserDefaults(suiteName:)` domains (cleaned via `removePersistentDomain(forName:)`) and unique temporary directories. Clean up in `defer` or `tearDown`/`addTeardownBlock` in XCTest (since XCTest retains instances until suite end; `deinit` is reliable only in Swift Testing `final class` suites). Never touch `UserDefaults.standard`, real Keychain items, or shared Documents directories in unit tests.
- Stress fixed flaky tests with `-test-iterations 10 -run-tests-until-failure -test-repetition-relaunch-enabled YES` (never `-retry-tests-on-failure`; check `.xctestplan` repetition settings too), followed by the final gate's 2 back-to-back full runs.

## CI and verification

- Batch per-file subprocess loops (for example calling `plutil` once per `.stringsdata` file) into a single Python or Swift pass.
- Run read-only `xcresulttool` queries sequentially from one script on freshly written `.xcresult` bundles; concurrent invocations can race SQLite initialization and fail with `DBError`.
- Test project-generator caches (such as `xcodegen generate --use-cache`) against both source changes and metadata changes (deleted `Info.plist`, added String Catalog locales) before adopting them.
- Skip redundant project regeneration when the preceding step in the same script already generated it cleanly.

## Deps

- Check SwiftPM manifests (`Package.swift`) and `Package.resolved` for newer compatible releases, respecting major constraints imposed by binary SDKs. For generated Xcode projects (for example XcodeGen `project.yml`), check whether `Package.resolved` is tracked and whether package versions are pinned or ranged.
- Rebuild vendored native or static libraries through the repository's pin script rather than hand-editing outputs, and re-run any linked-library verification tests.
