# Issue 7: Multi-display overlay support

## What to build

Extend BreakOverlayWindow to cover all connected displays simultaneously. When a break starts, create one overlay window per screen in NSScreen.screens, each covering that screen's full frame. When displays are connected or disconnected during a break, handle the change gracefully. When the break ends, dismiss all overlay windows.

## Acceptance criteria

- [ ] One BreakOverlayWindow is created per screen in NSScreen.screens on break start
- [ ] Each window covers its screen's full bounds at `.screenSaver` level
- [ ] All windows show the same content (T-Rex, countdown, message)
- [ ] All windows are dismissed together on `.breakEnded`
- [ ] Connecting a new display during a break does not leave it uncovered
- [ ] Disconnecting a display during a break does not crash the app

## Blocked by

- Issue #4: Break overlay — primary display
