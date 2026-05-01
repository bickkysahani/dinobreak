# Issue 2: ActivityMonitor + Accessibility permission prompt

## What to build

Implement ActivityMonitor as a class that installs a global CGEvent tap to observe mouse movement, mouse clicks, and key presses system-wide. It maintains a running "last active" timestamp and publishes the current continuous session duration on a regular tick (every 10 seconds). If the gap between two observed events exceeds the idle threshold from SettingsStore, the session duration resets to zero. On first launch, show a user-facing prompt explaining that Accessibility permission is required to monitor input, then open System Settings to the Accessibility pane.

## Acceptance criteria

- [ ] ActivityMonitor installs a CGEvent tap covering mouse movement, clicks, and key presses
- [ ] Session duration is published every 10 seconds via a Combine publisher
- [ ] Gap exceeding `idleThreshold` resets session duration to zero
- [ ] ActivityMonitor accepts an injected clock and event source for testability
- [ ] Tests cover: session duration accumulation, idle reset at threshold, no reset below threshold
- [ ] On first launch (or when Accessibility permission is missing), a dialog explains why the permission is needed and opens System Settings > Privacy & Security > Accessibility
- [ ] App handles the case where Accessibility permission is denied gracefully (shows status in menu bar)

## Blocked by

- Issue #1: App scaffold + SettingsStore + menu bar skeleton
