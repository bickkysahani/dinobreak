# PRD: DinoBreak — macOS Forced Break Enforcer

## Problem Statement

Knowledge workers and casual Mac users routinely spend hours in front of their screens without taking breaks — whether coding, watching content, or scrolling. Existing solutions like macOS Screen Time are opt-in and easy to dismiss. There is no lightweight macOS utility that genuinely forces the user to step away from their screen at a regular cadence, covering all apps including full-screen video.

## Solution

A macOS menu bar utility ("DinoBreak") that monitors continuous active screen time via keyboard and mouse input, warns the user 2 minutes before a break is due, then displays a full-screen, immovable dinosaur overlay for the configured break duration. The overlay covers all apps including full-screen apps and cannot be dismissed without either waiting out the timer or completing a deliberate friction step. The app runs silently in the background, launches at login, and exposes minimal configuration via a menu bar popover.

## User Stories

1. As a Mac user, I want the app to track my continuous active screen time so that it knows when I need a break.
2. As a Mac user, I want idle periods longer than a configurable threshold to reset my work timer so that stepping away briefly doesn't count against my break schedule.
3. As a Mac user, I want a 2-minute warning notification before a forced break so that I can save my work and reach a stopping point.
4. As a Mac user, I want the break overlay to appear on top of all windows and full-screen apps so that I cannot ignore it by switching to a movie or game.
5. As a Mac user, I want the overlay to display a large animated dinosaur so that the break screen is memorable and slightly fun rather than punishing.
6. As a Mac user, I want the overlay to show a countdown timer so that I know exactly how long until I can return to work.
7. As a Mac user, I want the overlay to display a short motivational message so that the break feels intentional and positive.
8. As a Mac user, I want the overlay to be completely immovable and undismissable during the break so that I am genuinely forced to step away.
9. As a Mac user, I want an emergency bypass option that requires me to type a confirmation phrase so that I can exit in genuine emergencies without making it trivially easy.
10. As a Mac user, I want the app to live in the menu bar with no Dock icon so that it stays out of my way while always running.
11. As a Mac user, I want the menu bar icon to display my time remaining until the next break (e.g., "42m") so that I can glance at my progress.
12. As a Mac user, I want to click the menu bar icon to open a popover with my current session status so that I always know where I stand.
13. As a Mac user, I want two sliders in the popover — one for work duration, one for break duration — so that I can configure my schedule without a separate settings window.
14. As a Mac user, I want the default work duration to be 60 minutes so that the app works well out of the box.
15. As a Mac user, I want the default break duration to be 5 minutes so that the app works well out of the box.
16. As a Mac user, I want the idle reset threshold to be configurable so that I can decide how long an away-from-desk pause counts as a break.
17. As a Mac user, I want to pause the app for a preset duration (30 min, 1 hour, until tomorrow) so that I can suppress breaks during calls or presentations without permanently disabling the app.
18. As a Mac user, I want pauses to be time-limited only — no indefinite disable — so that I cannot accidentally leave the app disabled forever.
19. As a Mac user, I want the menu bar popover to show a "Resume now" button when paused so that I can re-enable monitoring before the pause expires.
20. As a Mac user, I want to be prompted to enable launch-at-login on first run so that the app is always active without me remembering to open it.
21. As a Mac user, I want the app to request Accessibility permissions on first launch with a clear explanation so that I understand why they are needed.
22. As a Mac user, I want the overlay to appear on all connected displays simultaneously so that a second monitor is not an escape hatch.
23. As a Mac user, I want the work timer to resume automatically after the break ends so that the cycle restarts without any action from me.
24. As a Mac user, I want the app to handle my Mac sleeping or the screen locking gracefully so that wake time doesn't incorrectly count as continuous screen time.
25. As a Mac user, I want the menu bar icon to visually indicate when the app is paused so that I can see at a glance that monitoring is suspended.

## Implementation Decisions

### Modules

**ActivityMonitor**
- Uses a CGEvent tap to observe mouse movement, mouse clicks, and key presses system-wide.
- Maintains a running "last active" timestamp.
- Exposes a publisher/callback with the current continuous session duration, updated on a regular tick (e.g., every 10 seconds).
- If the gap between two events exceeds the idle threshold, the session duration resets to zero.
- Requires the Accessibility permission to install a global event tap.

**BreakScheduler**
- Pure state machine with states: `monitoring`, `warning`, `onBreak`, `paused`.
- Subscribes to ActivityMonitor's session duration stream.
- Transitions: `monitoring` → `warning` at (workDuration − 2 min); `warning` → `onBreak` at workDuration; `onBreak` → `monitoring` after breakDuration; any state → `paused` on pause command.
- Fires events that the app layer listens to: `.warningFired`, `.breakStarted`, `.breakEnded`, `.pauseStarted`, `.pauseEnded`.
- Holds no UI references — purely logic.

**SettingsStore**
- Wraps UserDefaults with typed, observable properties: `workDuration`, `breakDuration`, `idleThreshold`, `launchAtLoginEnabled`.
- Provides sensible defaults (60 min / 5 min / 2 min idle).
- Observable via Combine so UI binds directly.

**NotificationManager**
- Wraps UNUserNotificationCenter.
- Requests notification permission on first use.
- Single responsibility: schedule and cancel the 2-minute warning local notification.

**BreakOverlayWindow**
- Custom NSWindow subclass with `level = .screenSaver` (or higher) to sit above all normal windows and full-screen apps.
- Created for each connected screen (NSScreen.screens), covering full bounds.
- Intercepts all keyboard and mouse events; blocks passthrough entirely.
- Hosts a SwiftUI view with: animated dinosaur asset, countdown timer, motivational message, hidden emergency bypass field.
- Emergency bypass: after 3 clicks in a corner, a text field appears prompting the user to type "I need to skip this break". On match, the overlay dismisses and logs the skip.
- Dismisses automatically when BreakScheduler fires `.breakEnded`.

**MenuBarController**
- NSStatusItem with a text label showing time remaining (e.g., "42m") or a pause indicator ("⏸").
- Popover (NSPopover) hosts a SwiftUI view with: session progress, work/break duration sliders, idle threshold control, pause presets, app version.
- Responds to BreakScheduler state changes to update the icon and popover content.

**LoginItemManager**
- Uses SMAppService (macOS 13+) for launch-at-login registration.
- Called once on first launch with a prompt; persists the user's choice in SettingsStore.

### Architecture
- SwiftUI for all view code; AppKit for window/status item management.
- Combine for reactive data flow between modules.
- Minimum deployment target: macOS 13 Ventura (required for SMAppService).
- No third-party dependencies except an animated dinosaur asset (Lottie or a GIF).

### Permissions
- Accessibility permission: required for CGEvent tap (ActivityMonitor).
- Notifications permission: required for 2-minute warning (NotificationManager).
- Both requested at first launch with user-facing explanations.

## Testing Decisions

**What makes a good test:** Tests should verify observable behavior and state transitions, not internal implementation. Test what the module produces given inputs — not how it produces it. No mocking of internals; mock only at module boundaries (e.g., inject a fake clock, a fake event source).

**Modules to test:**

- **ActivityMonitor**: Given a sequence of synthetic events with timestamps, assert the emitted session duration is correct. Assert that a gap exceeding the idle threshold resets the session to zero. Inject a fake event source and clock rather than using real system events.

- **BreakScheduler**: Given a mocked ActivityMonitor emitting session durations, assert the correct state transitions fire at the right thresholds. Assert that pause commands prevent transitions. Assert that break-end triggers a reset. Use a fake clock to avoid real timers.

- **SettingsStore**: Assert that values persist across store instances (via a test UserDefaults suite, not the real suite). Assert defaults are applied when no value is stored. Assert that changes are published via Combine.

## Out of Scope

- Windows or Linux support.
- iCloud sync of settings across multiple Macs.
- Usage statistics or history (total breaks taken, skips logged, etc.).
- Website or app blocking during breaks (this is a break enforcer, not a blocker).
- Custom break activities or guided stretches.
- Multiple schedule profiles (e.g., different settings for weekdays vs. weekends).
- Sounds or audio during the break screen.
- Integration with calendar apps to auto-pause during meetings.

## Further Notes

- The animated dinosaur asset should be a Lottie animation or high-quality GIF; a T-Rex is the obvious choice (nod to the Chrome offline dinosaur game).
- The overlay's dark background color should be near-black (#0D0D0D) to feel distinct from a crash screen but still full-coverage.
- The motivational message can be one of a small rotating set: "Stretch. Breathe. You've earned this.", "Your eyes need a rest.", "Step away. The code will still be there.", etc.
- The emergency bypass interaction (3-corner-clicks → type phrase) should be deliberately obscure — not documented in the UI — so it functions as a last resort rather than a known shortcut.
- SMAppService requires the app to be code-signed; plan for a Developer ID certificate or TestFlight distribution from the start.
