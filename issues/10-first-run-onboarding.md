# Issue 10: First-run onboarding (launch at login)

## What to build

On first launch, after the Accessibility permission prompt from Issue #2, show a simple dialog asking "Start DinoBreak automatically when you log in?" with "Yes, always" and "Not now" buttons. If the user confirms, register the app with SMAppService for launch at login. Persist the user's choice in SettingsStore. Expose a toggle in the menu bar popover to change this choice later.

## Acceptance criteria

- [ ] First-run dialog appears once, on the first launch only
- [ ] "Yes, always" registers the app with SMAppService and persists the choice
- [ ] "Not now" skips registration and persists the choice (dialog does not reappear)
- [ ] Menu bar popover includes a "Launch at login" toggle that reflects and updates the SMAppService registration
- [ ] Toggle change takes effect immediately without requiring a restart
- [ ] App handles the case where SMAppService registration fails gracefully (shows an error, does not crash)

## Blocked by

- Issue #1: App scaffold + SettingsStore + menu bar skeleton
