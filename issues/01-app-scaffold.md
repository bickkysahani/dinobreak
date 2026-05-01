# Issue 1: App scaffold + SettingsStore + menu bar skeleton

## What to build

Bootstrap the DinoBreak Xcode project as a macOS menu bar app (no Dock icon). Implement SettingsStore backed by UserDefaults with typed, Combine-observable properties for work duration (60 min default), break duration (5 min default), and idle threshold (2 min default). Wire up a minimal NSStatusItem that shows the text "DinoBreak" in the menu bar. The app should have no window and no Dock icon.

## Acceptance criteria

- [ ] Xcode project targets macOS 13 Ventura minimum, uses SwiftUI + AppKit
- [ ] App has no Dock icon (LSUIElement = YES in Info.plist)
- [ ] NSStatusItem appears in the menu bar showing "DinoBreak"
- [ ] SettingsStore exposes `workDuration`, `breakDuration`, `idleThreshold` as `@Published` properties
- [ ] Defaults are applied when no value is stored (60 min / 5 min / 2 min)
- [ ] Values survive app restart (persisted via UserDefaults)
- [ ] SettingsStore tests pass using an isolated test UserDefaults suite

## Blocked by

None — can start immediately.
