# RELAYmaster

Two skills for designing relay control circuits.

- **relay-ladder-design**: draws relay ladder diagrams in pure relay terms and requires a simulation of timing-dependent circuits (counters, toggles) before they are shown.
- **simurelay-circuit-builder**: generates SimuRelay (.smrl) circuit files with Python, opens them in the SimuRelay app and tests them.

Suggested workflow: describe the behaviour, simulate the logic in Python, generate the .smrl file, open it in SimuRelay and test it.
