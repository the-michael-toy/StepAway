# Changelog

## Version 1.24

- New app icon: a person walking out of a sunlit doorway, away from the desk

## Version 1.23

- Replaced "Reset Timer" menu item with separate **Stop** and **Restart** menu items for clearer control
- Moved "Launch at Login" from the menu bar into the Settings window
- Removed "Enable StepAway" checkbox from Settings (use Stop/Restart instead)

## Version 1.22

- Added always-visible "We're walking, We're walking ..." menu item so you can tell StepAway you're getting up to walk at any time, not just from the walk alert
- Available in running, snoozed, and paused-until-break states
- Renamed `alertActionGettingUpToWalk` event to `gettingUpToWalk` to reflect broader usage

## Version 1.21

- Fixed bug where timer could get stuck in "away" state after using "Getting up to walk"
- The ActivityMonitor and AppCoordinator could desync if mouse movement was detected while the congrats modal was showing, causing the app to never detect the user's return
- Activity during congrats now re-asserts the away state to keep the ActivityMonitor in sync

## Version 1.20

- Added "This is me, getting up to walk" as the default walk alert button
- Clicking it shows a 60-second congratulatory modal that blocks all interaction
- Activity is ignored while the congrats modal is visible (no accidental timer reset on the way out)
- Walk alert now has three buttons: walk, snooze 5 min, or grind it out
- Added 4 unit tests for new congrats state machine transitions

## Version 1.19

- Refactored MenuBarController into focused single-responsibility files
- Walk alert is now truly modal: keystrokes beep, clicks on other apps beep and yank focus back
- Settings now pauses everything (timer and idle detection stop while open)
- About and Debug Log windows no longer fight with the walk alert
- Walk alert defers while any app window is open, comes back when it closes
- Added 37 unit tests covering all state machine transitions

## Version 1.18

- Added explicit AppCoordinator state machine (`State`/`Event`/`Effect`) for transition-driven behavior
- Added "Last task, then break" flow (pause reminders until away -> return)
- Updated walk alert actions to "5 more minutes" and "Last task, then break"
- Updated menu bar status icons for working/paused/away/disabled states
- Added hidden debug event log viewer (Option-open menu to reveal)
- Added 45-minute option to timer interval and idle timeout sliders

## Version 1.16

- Fixed menu bar not showing stop icon when app launches in disabled state

## Version 1.15

- Fixed "Still there?" window appearing when StepAway is disabled

## Version 1.14

- Menu bar now shows red stop symbol when disabled for clearer visual feedback

## Version 1.13

- Fixed idle detection not seeing keystrokes
- Fixed focus not restoring to previous app after "Still there?" dialog dismissed
- Fixed "OK, I'll Walk!" button: now pauses timer until you return
- Walk alert auto-dismisses when user goes idle
- Added progress bar to "Still there?" window showing countdown to auto-dismiss
- Added 5s and 10s test intervals in settings

## Version 1.12

- Walk alert now auto-dismisses if user goes idle while alert is showing
- Timer display now shows 0:00 when it fires (instead of 0:01)

## Version 1.11

- Added disclaimer to About window noting AI-assisted development
- Added "Built with Claude Code" link in About window

## Version 1.1

- Added Settings window with help tooltips for each option
- Added option to disable "Still there?" confirmation dialog
- Added configurable warning sound with sound picker and test button
- Added settings validation: sliders auto-adjust to prevent nonsensical configurations

## Version 1.01

- Fixed crash when closing About window
- "Still there?" dialog now appears near the mouse cursor instead of screen center
- "Still there?" dialog floats above other windows
- Added warning sound and yellow flash 10 seconds before "Still there?" auto-dismisses

## Version 1.0

- Initial release
