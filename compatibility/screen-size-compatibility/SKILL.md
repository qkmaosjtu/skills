---
name: screen-size-compatibility
description: Assess and improve Android screen size, window size, orientation,
  resizability, aspect ratio, foldable posture, multi-window, ChromeOS, desktop,
  external display, keyboard, mouse, touchpad, and large-screen compatibility.
  Use this skill when asked to evaluate whether an Android UI works across phone,
  tablet, foldable, desktop-style, or large-screen environments, especially
  before targetSdk upgrades such as Android 17/API 37.
license: Complete terms in LICENSE.txt
metadata:
  author: qkmaosjtu
  last-updated: '2026-06-21'
  keywords:
  - android
  - screen size
  - large screens
  - foldables
  - orientation
  - resizability
  - aspect ratio
---

## Workflow

Use this skill to find layout and windowing risks before claiming an Android app
supports tablets, foldables, desktop-style windows, or targetSdk behavior that
ignores orientation and resizability restrictions on large screens.

### Step 1: Identify UI technology and related skills

- If the app is fully Compose and needs implementation changes, use the
  `adaptive` skill for Compose-specific adaptive UI work.
- If the app is XML Views or hybrid and the user wants migration work, use the
  XML-to-Compose migration skill where appropriate.
- If the risk is targetSdk or Android release behavior, use
  `system-compatibility` first and then return to this skill for UI fixes.

### Step 2: Inspect manifest and configuration assumptions

Review:

- `screenOrientation`, `resizeableActivity`, `minAspectRatio`, `maxAspectRatio`,
  layout direction, display cutout, and activity embedding declarations.
- Configuration changes handled by activities and whether state survives
  rotation, resize, multi-window, and process recreation.
- Fixed pixel or fixed dp assumptions, hard-coded breakpoints, and layouts that
  assume a single phone portrait viewport.
- IME behavior, bottom navigation, modal surfaces, dialogs, and critical buttons
  near system bars.

### Step 3: Audit large-screen behavior

For every major screen, determine whether it should be:

- Single-pane with sensible max width.
- List-detail or supporting-pane.
- Grid or responsive column layout.
- Task-specific full-screen, immersive, or fixed-orientation experience with a
  documented exception.

Check touch targets, line length, information density, focus order,
keyboard/mouse navigation, accessibility scaling, and whether content is
clipped, stretched, letterboxed, or hidden.

### Step 4: Include Android 17/API 37 large-screen risk

For apps targeting Android 17/API 37 or higher, orientation, aspect-ratio, and
resizability restrictions are ignored on large screens (`sw >= 600dp`) and the
Android 16 opt-out is no longer available. Treat any reliance on these
restrictions as a compatibility bug unless the app has a documented platform
exception.

### Step 5: Build the visual test matrix

Cover the smallest set of viewports that proves support:

- Compact phone portrait and landscape.
- Medium width and height-constrained windows.
- Expanded tablet landscape and portrait.
- `sw >= 600dp` large screen with targetSdk behavior enabled.
- Foldable book/tabletop postures when supported.
- ChromeOS or desktop-style freeform resize when supported.
- External keyboard, mouse, or touchpad when the app claims desktop-style
  support.

Use screenshot tests when practical. Manual screenshots are acceptable for early
triage, but final compatibility claims need repeatable tests or a documented
manual verification matrix.

### Step 6: Report findings

Report each issue with affected screens, viewport, root cause, recommended fix,
test evidence, and whether it blocks targetSdk release readiness.
