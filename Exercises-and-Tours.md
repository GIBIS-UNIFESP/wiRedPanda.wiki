This page covers wiRedPanda's built-in guided learning content: step-by-step circuit-building **Exercises** and guided UI **Tours**, both driven by JSON content files and reachable from the **Learn** menu.

---

## Overview

- An **Exercise** (`App/Exercise/`) is a step-by-step circuit-building challenge, validated live against the scene as the user works — e.g. "place an AND gate," "wire the switches to it," "toggle the switches and observe the LED."
- A **Tour** (`App/Tour/`) is a guided walkthrough of the UI itself: a sequence of spotlighted widgets with explanatory callouts, e.g. "here's the Gates tab," "here's the canvas."

Both are authored as `.json` content files (not compiled into C++), driven at runtime by a small engine, and share a common step-sequencing base so the two systems stay consistent.

---

## Engines and Overlays

| Exercise system                       | Tour system                     | Shared base                     |
|----------------------------------------|----------------------------------|----------------------------------|
| `App/Exercise/ExerciseEngine.cpp/h`   | `App/Tour/TourEngine.cpp/h`     | `App/Core/StepEngineCore.h`     |
| `App/Exercise/ExerciseOverlay.cpp/h`  | `App/Tour/TourOverlay.cpp/h`    | —                                |
| `App/Exercise/ExerciseStep.h`         | `App/Tour/TourStep.h`           | —                                |

- The **Engine** loads a `.json` file from a Qt resource path (e.g. `:/Exercises/basic-and-gate.json`) via `loadFromResource()`, tracks the current step, and exposes signals (`stepChanged`, `exerciseCompleted`/`tourCompleted`, `retranslated`) that `MainWindow` connects to.
- The **Overlay** is the visible in-canvas widget: for Exercises, an instruction/hint panel; for Tours, a spotlight over the target widget plus a callout with heading/body text.
- `ExerciseEngine` binds to a `Scene` and auto-advances a step once its `requiredElements`/`requiredConnections` conditions are met by the live circuit. `TourEngine` instead advances on user interaction (Next/Back/Finish) and optionally spotlights a named widget per step.

---

## UI Entry Point: the Learn Menu

`MainWindow` has a **Learn** menu containing **Exercises** and **Tours** submenus (see [Scene and UI](Scene-and-UI.md)). Each submenu is rebuilt every time it's opened (`QMenu::aboutToShow` → `MainWindow::populateContentMenu()`):

1. An **"Open My Exercises Folder"** / **"Open My Tours Folder"** action at the top (see discovery locations below).
2. A separator.
3. One action per discovered exercise/tour, titled from its `.json` `title` field, with a checkmark icon if already completed (progress is tracked in `Settings`) and its `description` shown as a status-tip. Clicking loads and immediately starts that exercise/tour.

There is no separate modal browser dialog — the Learn menu itself is the picker.

On a user's very first launch of the app, `MainWindow` auto-starts the built-in `ui-overview` tour
automatically (in interactive mode only, and only once — gated on `Settings::welcomeTourShown()`),
so new users get a guided walkthrough without having to find the Learn menu themselves.

---

## Content Discovery: Three Tiers

`App/Core/ExerciseTourResources::discover()` merges content from three locations every time a Learn submenu opens, so anyone can add their own without touching C++:

1. **Built-in** — ships compiled into the app, from `App/Resources/Exercises/` and `App/Resources/Tours/`.
2. **Per-user** — click **"Open My Exercises/Tours Folder"** to open (creating if needed) a plain folder next to the installed app (`<install dir>/Exercises` or `Tours`), falling back to `Documents/wiRedPanda/Exercises`/`Tours` if the install directory isn't writable. Drop a `.json` file there and reopen the menu.
3. **Managed/AppData** — for a teacher or IT admin provisioning a shared install: `.json` files placed in the platform's `QStandardPaths::AppDataLocation` (e.g. `%APPDATA%\GIBIS-UNIFESP\wiRedPanda\Exercises` on Windows, `~/.local/share/wiRedPanda/Exercises` on Linux) are always scanned but have no dedicated "open folder" button — this tier is intentionally not something an end user needs to discover.

If an `id` collides across sources, the built-in file wins and the duplicate is silently skipped — `id` must be globally unique across **both** Exercises and Tours (the translation catalog is keyed by `id` alone, with no folder namespacing).

---

## Content Schema

### Exercise (`.json`)

```json
{
  "id": "basic-and-gate",
  "title": "Building an AND Gate Circuit",
  "description": "Learn to place logic gates, add inputs and outputs, and wire them together.",
  "steps": [
    {
      "key": "place-and-gate",
      "instruction": "Place an AND gate on the canvas",
      "hint": "Click the Gates tab in the left panel, then drag the AND gate onto the canvas.",
      "requiredElements": [{ "type": "And", "minCount": 1 }],
      "requiredConnections": [],
      "click": ["gatesTab"]
    }
  ]
}
```

- `steps[].requiredElements` — `{ "type": "<ElementType>", "minCount": N }`; auto-advances once the scene has at least `minCount` elements of that type. `type` must exactly match an `Enums::ElementType` key (`App/Core/Enums.h`), resolved via `ElementFactory::textToType()`.
- `steps[].requiredConnections` — `{ "fromType": "<ElementType>", "toType": "<ElementType>", "minCount": N }`.
- A step with both empty/absent is an "observe" step — it never auto-advances; the user clicks Next/Finish.
- `steps[].click` — a closed, hardcoded set of widget/action IDs run before the step is shown, resolved only by `MainWindow::clickTarget()` (not data-driven). Currently includes things like `ioTab`, `gatesTab`, `combinational`, `memoryTab`, `actionPlay`, `actionWaveform`, and `bwd:`-prefixed IDs for BeWavedDolphin.
- `steps[].context` — `"circuit"` (default) overlays the canvas; `"bwd"` overlays the BeWavedDolphin waveform window instead.

### Tour (`.json`)

```json
{
  "id": "ui-overview",
  "title": "wiRedPanda Interface Tour",
  "description": "A guided walkthrough of the main interface — palette, canvas, toolbar, and properties panel.",
  "steps": [
    {
      "key": "logic-gates",
      "title": "Logic Gates",
      "body": "The Gates tab contains AND, OR, NOT, NAND, NOR, XOR, and other fundamental logic gates.",
      "target": "gatesTab",
      "click": ["gatesTab"]
    }
  ]
}
```

- `steps[].target` — which widget to spotlight, a closed set resolved by `MainWindow::resolveTourTarget()` (e.g. `toolbar`, `elementPalette`, `gatesTab`, `ioTab`, `canvasArea`, `elementEditor`, `searchBar`, plus `bwd:`-prefixed targets). Empty string or `"none"` shows a centered, un-spotlit callout.
- `click` works the same as in Exercises.

Both schemas share `id`/`title`/`description`/`steps[].key` semantics — `key` is used **only** to build translation-catalog keys (never read by engine logic); omit it and that step's text falls back to English-only.

---

## Current Catalog

- **9 built-in exercises**: `basic-and-gate`, `basic-or-not-gates`, `clock-led-waveform`, `combinational-circuits-one/two/three`, `sequential-circuits-one/two/three`.
- **1 built-in tour**: `ui-overview`.

---

## Contributor Workflow

1. Drop a new `.json` file into `App/Resources/Exercises/` or `App/Resources/Tours/` with a globally unique `id`.
2. Reconfigure (`cmake --preset debug`) — new files are discovered automatically, no C++ or `.qrc` edit needed.
3. Regenerate the Weblate translation catalog and commit the result:

   ```bash
   python3 Scripts/generate_exercise_tour_catalog.py
   ```

   (This also runs automatically as part of the `update_translations` build target — see the [Translation Guide](How-to-translate.md).)

`CONTRIBUTING.md` lists "Add a circuit Exercise or guided UI Tour" as its own contribution category alongside code and translations — see `App/Resources/Exercises/README.md` and `App/Resources/Tours/README.md` in the main repo for the full schema reference this page summarizes.

---

## See Also

- [Scene and UI](Scene-and-UI.md) — The Learn menu and other MainWindow chrome
- [Architecture Overview](Architecture-Overview.md) — Where `App/Exercise/` and `App/Tour/` fit in the overall project structure
- [How to Create a New Logic Element](How-to-create-a-new-logic-element.md) — Pair a new element with an Exercise or Tour that showcases it
- [Translation Guide](How-to-translate.md) — How Exercise/Tour text gets translated
