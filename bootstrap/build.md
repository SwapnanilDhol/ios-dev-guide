# Build Gate

## Principles

1. Build and test with the host app's `scripts/xcb`, not bare `xcodebuild`. It takes the same arguments and queues builds so that parallel agent sessions do not compile at the same time.
2. Pass `-quiet` for routine builds so logs stay small. For errors and warnings only, use `rtk err scripts/xcb …`.
3. Treat **exit code** as source of truth (`0` = success). Some wrappers may print a trailing `ok` even on failure — trust the process exit code.
4. Verify Release with archive before shipping — simulator Debug can hide `canImport` / linker issues.

## Recipe

```bash
cd /path/to/HostApp && scripts/xcb \
  -scheme <Scheme> \
  -destination 'platform=iOS Simulator,name=<Simulator>' \
  -quiet build
```

Discover simulators: `scripts/xcb -scheme <Scheme> -showdestinations` (queries are not queued).

Build products: `"$(scripts/xcb --dd)/Build/Products/Debug-iphonesimulator/<App>.app"`.

The canonical copy of the wrapper is [`../scripts/xcb`](../scripts/xcb) in this kit. It has no project-specific settings; `scripts/bootstrap-new-app.sh` copies it into a new host app.

## Sharing the Mac

Several agent sessions build on one Mac at the same time. In the session history from October to December 2026, builds that overlapped another session's build took two to three times as long, simulators left booted ran the Mac out of memory, and throwaway build folders filled the disk.

What `scripts/xcb` does about it:

- **One build at a time** across every repository that uses it (a kernel file lock under `~/Library/Caches/xcb`, released automatically if the build dies). It prints who holds the queue and how long it waited.
- **One DerivedData folder per checkout** under `~/Library/Caches/xcb/<repo>/`, and it deletes the folders of worktrees that no longer exist.
- **One Swift package checkout per repository**, shared by its worktrees.
- **arm64-only simulator builds** on Apple Silicon. A generic simulator destination otherwise compiles every file twice.
- `XCB_NO_LOCK=1` skips the queue; `XCB_ALL_ARCHS=1` keeps x86_64.

What agents must do themselves:

- Do not pass `-derivedDataPath`, least of all a new folder in `/tmp`. Each one is a cold build and 1 GB or more of disk.
- Do not wait on a build with a `sleep` loop. Run the build in the foreground with a timeout long enough to cover the queue, or as a background task, and wait for it to finish.
- Test narrowly while iterating (`-only-testing:<Target>/<Suite>`); run the full suite once before opening a pull request.
- A long `test` run holds the queue for every repository. For UI tests, run `build-for-testing` and then `test-without-building`; the second step is not queued.
- One simulator at a time. Reuse the project's existing simulator instead of `simctl create`, boot only the one being checked, and shut down the simulator you booted when you finish.

## Task completion rule

Do not mark implementation tasks complete until the app **compiles successfully**.

## Checklist

- [ ] Scheme and simulator names are documented in the host `AGENTS.md`
- [ ] The host app has `scripts/xcb` and routine builds use it
- [ ] No `-derivedDataPath` into `/tmp`, no `sleep` loops waiting on builds
- [ ] Exit code is checked, not log text alone
- [ ] The simulator booted for the check is shut down afterwards
- [ ] Archive path is used before App Store / TestFlight
