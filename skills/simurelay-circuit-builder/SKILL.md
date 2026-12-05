---
name: "simurelay-circuit-builder"
description: "Design relay control circuits (self-hold, interlock, forward/reverse, timers) for the SimuRelay Windows app by generating .smrl JSON files, opening and testing them via computer use."
---

# SimuRelay circuit builder

SimuRelay (Mordia Studio, Windows app) saves circuits as `.smrl` files, which are plain JSON. Generate the file with code, then open it in the app and run the simulation. Do NOT build circuits by dragging parts with the mouse: it is slow and untidy.

## Workflow
1. Clarify the logic (start/stop, interlocks, lamps, timers). Sketch nets on paper first: every wire is terminal-to-terminal.
2. Check for a generator in the user's test folder (`simurelay_gen.py`, `build_*.py`). If present, reuse it; if not, write one (see Schema below). Look at any existing `.smrl` the user has saved (stage it with device_stage_files) to copy the exact key set and part tags.
3. Write a build script that places parts on a grid and wires them, run it in the workspace, and commit the `.smrl` to the user's folder with device_commit_files.
4. Request computer-use access for SimuRelay (computer_resolve_access, then computer_request_access). Ctrl+O, click the File name box, type the full path, click Open.
5. Check the layout visually (see Layout rules). If it is off, edit positions in the script and regenerate.
6. Run the test sequence, report the result, press the stop button, and call computer_release_lock.

## Schema (what the generator must emit)
File = JSON list of items. Element keys: svgData, type, id, position, rotation, tag, comment, value, tagVisibility, margins, idNode1, idNode2, idElementNode1, idElementNode2, valueTimeOn, valueTimeOff, colorType, text, indexFontSize, terminalTags, frameIndex. A wire is an item with svgData "text", type "Connector", margins {start,center,end: 0.0}, idNode1/idNode2 = terminal indexes, idElementNode1/idElementNode2 = element ids, empty terminalTags.
- Grid is 30 units. Positions are part centres. Two-terminal parts are 120 units tall.
- Rotation 0 = upright, 2 = 180 degrees (use for sourcePlus so the terminal points down). Other rotations are untested: verify before relying on them.
- Part tags used so far: sourcePlus, sourceNegative, buttonNO, buttonNC, contactNO, contactNC, coil, lamp. Terminal labels: buttons/contacts 13/14 (NO) or 11/12 (NC), coil A1/A2, lamp X1/X2, sources + / -.
- Contacts take the label of their coil (e.g. -K1) and are linked to it by tag. Give coil, hold contact, lamp contact and interlock contact the matching tag.
- Save compact JSON, and use a NEW file name for every revision: SimuRelay does not reload a file that is already open.

## Layout rules (keep wiring tidy)
- Put supply (+) at the top and (-) at the bottom of one centre line; STOP button below +.
- One vertical column per rung: button, hold contact, interlock, coil. Rows on a shared 180-unit pitch so equal terminals line up horizontally.
- Chain nets neighbour-to-neighbour (button 13 -> hold 13 -> lamp contact 13) instead of tapping one far-away point; long rails crossing other terminals are what looks wrong.
- Mirror paired columns (forward/reverse) around the centre line. Put lamps in the coil row under their own contact so their return to (-) is short.
- Router draws U-shaped wires when terminals exit in opposing directions, so keep connected terminals facing each other or in line.

## Standard patterns
- Self-hold: +, NC stop, NO start with NO hold contact (same -K tag) in parallel across it, coil, -.
- Electrical interlock: in each coil rung add an NC contact of the OTHER relay in series with the coil.
- Indicator: NO contact of the relay feeding a lamp to (-).
- Forward/reverse: common STOP, S1/K1/K2-NC/H1 on one side and S2/K2/K1-NC/H2 mirrored.

## Testing in the app
- Press Play (top toolbar). The stop button replaces it at about (28,63).
- Buttons act on mouse down/up with a short hold: use computer_mouse_move, computer_left_mouse_down, wait 1s, computer_left_mouse_up. A plain click may only select. The first press after Play sometimes only selects the button; press again.
- Red wire = powered, blue = return, yellow coil / red lamp = energized.
- Standard sequence for fwd/rev: S1 (K1+H1 on, holds), S2 while K1 runs (must be blocked), STOP (all off), S2 (K2+H2 on), S1 while K2 runs (must be blocked), STOP.
- Known flaky: after pressing STOP the simulation sometimes stops responding to other buttons. Stop and Play again to reset. If a test step cannot be completed, say so; never report it as passed.

## Computer-use gotchas
- File Explorer is click-only: typing fails if the dialog was not focused. Click the File name box (about (670,743)) before typing; Open is about (1205,775).
- Windows toasts and helper apps can steal focus and cause "not in allowed applications" errors: wait, or use computer_open_application once. open_application can spawn a duplicate window, so prefer the taskbar icon.
- The Documents folder may be blocked; ask the user for a test folder.
- Do not drag parts, wire by dragging, or copy/paste circuits in the GUI: all proved unreliable.
- Never say a file was saved unless it was written and verified.
