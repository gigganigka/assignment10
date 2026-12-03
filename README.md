# COINBOUND

## Student verification — confirmation recorded 2026-12-03

> I personally tested the game for Assignment 10. Everything works.

«Я лично проверил игру по заданию 10. Всё работает».

The project author confirmed this personal playtest. This current confirmation supersedes earlier preparation notes that gameplay testing was pending.

Individual 2D landscape platformer by Daryn Talgatov for Assignment 8-9.

Collect coins, reach portals and defeat the boss. Controls: A/D or arrows, Space to jump, X to fire; mobile stick, JUMP and FIRE.

Open with Unity 6000.6.2f1. Let Package Manager restore packages, then run Tools > Mobile Game > 1. Prepare Project and Bake UI and open Assets/mainmenu.unity.

Three screens: Main Menu, HUD and Pause. Landscape Canvas Scaler: 1920x1080, Match 1. Foreground controls use SafeArea.

Builds: menu command 6 for Windows; command 5 for Web/Safari; command 4 exports an unsigned iOS Xcode project. See Docs/IOS_WEB_RU.md.

GDD: Docs/GDD.pdf. Submission checklist and actual verification status: Docs/SUBMISSION_STATUS.md.

The current source upload comes from the student-supplied Assets archive. Packages and ProjectSettings were restored from the prepared project baseline because the upload did not include them. The student has confirmed successful personal gameplay testing.

AI assistance is disclosed in AI_LOG.txt. The assignment forbids code-writing agents; prior Codex modifications conflict with that condition. The log does not waive that rule. The student's personal gameplay confirmation is recorded above.

## Assignment 10: Three enemy types

New encounter: `enemy_lab`, started by Play before the original campaign. Read [setup and tuning](Docs/Assignment10/START_RU.md), [script map](Docs/Assignment10/SCRIPT_MAP.md), and [required playtest proof](Docs/Assignment10/PROOF_CHECKLIST.md). Three separate state machines and persistent tuning assets are included. Agent use is permitted for Assignment 10; see DECISIONS.md. The student has confirmed successful personal gameplay testing.


## Source project

This Assignment 10 submission continues [Assignment 8-9](https://github.com/gigganigka/assignment8-9). Imported from branch `feature/assignment10-enemies`, commit `25e152163fb3376d97031537471171829a76b3c8`. The separately supplied AI_LOG.txt and DECISIONS.md are included in the repository root.

The embedded PS4 signing passcode in the Web build profile was cleared before publication.
