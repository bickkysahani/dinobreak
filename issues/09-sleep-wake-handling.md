# Issue 9: Sleep/lock/wake handling

## What to build

Subscribe to NSWorkspace notifications for system sleep (`willSleepNotification`), screen lock (`screensDidSleepNotification`), system wake (`didWakeNotification`), and screen unlock (`screensDidWakeNotification`). When sleep or screen lock is detected, pause ActivityMonitor's session counter so that the time asleep does not accumulate as active screen time. When wake or screen unlock is detected, resume monitoring from zero (treat it as an idle reset).

## Acceptance criteria

- [ ] System sleep pauses the ActivityMonitor session counter
- [ ] Screen lock pauses the ActivityMonitor session counter
- [ ] Wake from sleep resumes monitoring with session counter reset to zero
- [ ] Screen unlock resumes monitoring with session counter reset to zero
- [ ] A break that was in progress when sleep occurs is cancelled and the cycle restarts on wake
- [ ] No phantom screen time accumulates during sleep periods

## Blocked by

- Issue #2: ActivityMonitor + Accessibility permission prompt
