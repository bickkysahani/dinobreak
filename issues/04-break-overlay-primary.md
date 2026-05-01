# Issue 4: Break overlay — primary display

## What to build

Implement BreakOverlayWindow as a custom NSWindow subclass that covers the primary display at `.screenSaver` window level, placing it above all normal windows and full-screen apps. It hosts a SwiftUI view showing: a T-Rex Lottie animation (or high-quality GIF) centered on a near-black (#0D0D0D) background, a large countdown timer showing time remaining in the break, and a rotating motivational message ("Stretch. Breathe. You've earned this.", "Your eyes need a rest.", "Step away. The code will still be there."). All keyboard and mouse events are intercepted and blocked — nothing passes through to the app below. The overlay appears when BreakScheduler fires `.breakStarted` and auto-dismisses on `.breakEnded`.

## Acceptance criteria

- [ ] NSWindow appears at `.screenSaver` level, covering the full primary display bounds
- [ ] Window is not movable, not resizable, has no title bar or controls
- [ ] T-Rex animation plays continuously during the break
- [ ] Countdown timer shows remaining break time, updating every second
- [ ] Motivational message rotates through the defined set (one per break)
- [ ] All mouse and keyboard events are consumed — clicks and keypresses do not reach apps below
- [ ] Overlay appears immediately on `.breakStarted` and disappears on `.breakEnded`
- [ ] Background color is #0D0D0D

## Blocked by

- Issue #3: BreakScheduler (state machine + tests)
