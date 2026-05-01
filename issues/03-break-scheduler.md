# Issue 3: BreakScheduler (state machine + tests)

## What to build

Implement BreakScheduler as a pure state machine with no UI dependencies. It subscribes to ActivityMonitor's session duration publisher and manages four states: `monitoring`, `warning`, `onBreak`, `paused`. Transitions: `monitoring` → `warning` at (workDuration − 2 min); `warning` → `onBreak` at workDuration; `onBreak` → `monitoring` after breakDuration elapses; any state → `paused` on pause command; `paused` → `monitoring` when pause expires or is manually resumed. Fires typed events (`.warningFired`, `.breakStarted`, `.breakEnded`, `.pauseStarted`, `.pauseEnded`) that the rest of the app observes.

## Acceptance criteria

- [ ] BreakScheduler has no UIKit/AppKit/SwiftUI imports — pure logic only
- [ ] All four states are modelled as an enum with associated values where needed
- [ ] `.warningFired` fires exactly once per cycle, 2 minutes before break
- [ ] `.breakStarted` fires when workDuration is reached
- [ ] `.breakEnded` fires after breakDuration elapses, resetting back to `monitoring`
- [ ] Pause with a duration transitions to `paused`; auto-resumes to `monitoring` when duration expires
- [ ] BreakScheduler accepts an injected clock for testability
- [ ] Tests cover: warning threshold, break threshold, break end, pause/resume, idle reset propagation

## Blocked by

- Issue #2: ActivityMonitor + Accessibility permission prompt
