# Issue 8: Emergency bypass (corner clicks + phrase)

## What to build

Add a hidden emergency bypass to BreakOverlayWindow. After 3 clicks in the top-left corner of the overlay (within a 44×44pt hit area, within 2 seconds of each other), a text field appears with the placeholder "Type the phrase to continue". If the user types "I need to skip this break" and presses Return, the overlay dismisses immediately. The bypass mechanism is not documented anywhere in the UI.

## Acceptance criteria

- [ ] Three clicks in the top-left 44×44pt corner within 2 seconds reveal the text field
- [ ] Text field has placeholder text "Type the phrase to continue" — no other hint
- [ ] Typing "I need to skip this break" and pressing Return dismisses all overlay windows
- [ ] Incorrect phrase clears the field and hides it (user must do the 3-click sequence again)
- [ ] The text field and click target are invisible until activated — no visual affordance
- [ ] Bypass works on all overlay windows (multi-display) simultaneously

## Blocked by

- Issue #4: Break overlay — primary display
