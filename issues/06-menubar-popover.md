# Issue 6: Menu bar countdown + settings popover + pause controls

## What to build

Upgrade the menu bar icon to show the time remaining until the next break (e.g., "42m") when monitoring is active, or "⏸" when paused. Clicking the icon opens an NSPopover with a SwiftUI view containing: current session status (time worked / time until break), a work duration slider, a break duration slider, an idle threshold control, pause preset buttons (Pause 30 min, Pause 1 hour, Pause until tomorrow), and a "Resume now" button visible only when paused. All controls bind directly to SettingsStore and BreakScheduler.

## Acceptance criteria

- [ ] Menu bar icon shows time remaining (e.g., "42m") updated every minute
- [ ] Menu bar icon shows "⏸" when BreakScheduler is in `paused` state
- [ ] Clicking the icon opens a popover (not a menu)
- [ ] Popover shows current session progress (time worked, time until break)
- [ ] Work duration slider range: 10–120 minutes, step 5 min, bound to SettingsStore
- [ ] Break duration slider range: 1–30 minutes, step 1 min, bound to SettingsStore
- [ ] Idle threshold control range: 1–10 minutes, bound to SettingsStore
- [ ] "Pause 30 min", "Pause 1 hour", "Pause until tomorrow" buttons call BreakScheduler pause
- [ ] "Resume now" button is visible only in `paused` state and calls BreakScheduler resume
- [ ] Slider changes take effect immediately (next cycle, not requiring restart)

## Blocked by

- Issue #3: BreakScheduler (state machine + tests)
