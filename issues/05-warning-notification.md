# Issue 5: 2-minute warning notification

## What to build

Implement NotificationManager wrapping UNUserNotificationCenter. When BreakScheduler fires `.warningFired`, schedule a local notification with the message "Break starting in 2 minutes — finish your thought." When BreakScheduler fires `.breakStarted` or the session resets (idle detected), cancel any pending notification. Request notification permission on first use with a user-facing explanation.

## Acceptance criteria

- [ ] NotificationManager requests UNUserNotificationCenter authorization on first use
- [ ] A local notification is delivered when `.warningFired` fires
- [ ] Notification body reads "Break starting in 2 minutes — finish your thought."
- [ ] Pending notification is cancelled if break is pre-empted by an idle reset
- [ ] If notification permission is denied, the app continues functioning — notifications are optional
- [ ] No duplicate notifications are scheduled if `.warningFired` fires unexpectedly more than once

## Blocked by

- Issue #3: BreakScheduler (state machine + tests)
