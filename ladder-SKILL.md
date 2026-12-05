---
name: relay-ladder-design
description: Draw relay control circuits as ladder diagrams, rendered as an inline SVG in a dark GX-Works-style form. Use this skill whenever the user wants to design, draw, redraw, tidy, or visualize a relay circuit, relay ladder, ladder logic, relay counter, sequencer, latch/hold circuit, start-stop circuit, or interlock — including when they paste or upload a ladder screenshot and ask to reproduce or clean it up, or describe circuit behavior in words and want a diagram. Trigger even if the user says "ladder diagram," "relay logic," or names devices as X/Y/M without saying the word "skill." Do NOT convert the design into PLC application instructions (SFTL, counters, MOV, etc.) unless the user explicitly asks for a PLC version — this skill stays in pure relay terms.
---

# Relay Ladder Design

Draw relay circuits as ladder diagrams and render them as an inline SVG widget in the chat, using a dark GX-Works-style visual form.

This skill is for **physical relay logic** — coils, contacts, and wiring — not PLC application instructions. Describe behavior in real relay terms (a button energizes a coil; a self-hold contact keeps a relay latched; releasing the button drops its coil). Never use "step pulse," "clock," "scan," or PLC instruction mnemonics unless the user explicitly asks for a PLC conversion.

## Device naming convention

Always use these device letters and label them consistently:

- **X** = pushbutton / input (e.g. `X0`, `X1`)
- **Y** = output — a lamp or motor. **Put a short description of what the Y output is at the top of the diagram** (e.g. `Y1 = Lamp 1`, `Y2 = Motor`), so the reader knows what each output drives.
- **M** = relay — internal logic and latching (e.g. `M0`, `M1` … `M10`)

If the user gives their own mapping, follow it, but keep X = input, Y = output, M = relay unless told otherwise.

**Never invent extra device letters** (e.g. "MR", "MT", "MP", "MA") to stand for a sense like "released", "pulse", or "armed." A relay is always `M` followed by a number, numbered from `M0` upward (M0, M1, M2, …), and it has only NO and NC contacts — nothing else. Use plain numbers with no words. If you need a "button released" condition, use the pushbutton's own **NC** contact, not a specially-named relay.

## Output format

Render the diagram as an **inline SVG** using the visualization widget (show_widget). Do not produce a downloadable file unless the user asks. Before the first render, silently load the diagram design module (read_me). Do not narrate the tool machinery.

## Verify timing-dependent circuits before presenting

Simple combinational and latch circuits (start-stop, interlock, plain self-hold) can be drawn directly. But any circuit whose correctness depends on **edges or timing** — toggles / flip-flops, one-shots / pulse relays, edge detection, press-counted sequencers — is race-prone and must be **simulation-tested before it is shown to the user**, not after. Do not call such a circuit "reliable" on confidence alone; confidence is not verification.

To test, write a short scanning-solver script (Python) that models each coil equation, settles each input condition to a fixed point (re-evaluating until nothing changes, which also catches races via non-convergence), and steps the circuit through the relevant input sequence. Check the intended behavior AND the failure modes — e.g. for a toggle, verify it flips on/off correctly across many cycles AND that holding the button toggles only once. Only draw the circuit after the simulation passes. If a first design fails, fix the coil logic and re-test.

**Critical: for a PURE-RELAY circuit, do NOT model a one-scan lag (using a relay's previous-scan value).** That lag exists only on a PLC's sequential scan; real relays switch continuously and simultaneously. A pulse made from two relays energizing off the same instant (e.g. `M1 = M0 AND NOT M2` where M0 and M2 both come from the same press) will pass a scan-lag simulation but RACE in hardware and fail. To test relay timing honestly, model pure combinational settle and drive the pushbutton through distinct phases — PRESS (NO on, NC off) → dead-band (both off) → RELEASE (NC on, NO off) → dead-band — since the button's NO and NC are never closed together. Get time separation from the button's mechanical motion or a real time-delay relay, never from an assumed scan order.

Two hard-won facts about relay edge logic:
- **An arming/memory relay must self-hold through its OWN contact, not through the trigger.** If it holds through the button-sense relay, both drop in the same scan on release and the "armed-but-released" window never exists — nothing flips.
- **You cannot build a clean edge pulse from two relays that switch off the same instant.** In pure relays there is no scan order, so `pulse = trigger AND NOT latch` (both from the same press) races and produces no reliable pulse. Get the needed time separation physically: use the button's press-vs-release transition (NO and NC never overlap), or a real time-delay relay. Never rely on an assumed PLC scan sequence for a hardware relay circuit.

State the physical-timing caveat when relevant: a clean one-scan pulse is automatic on a PLC scan, but on physical relays it depends on pickup order, so a small delay on the latch relay may be needed.

## Visual form (match this exactly)

The diagram imitates the dark GX Works ladder editor:

- **Background:** dark (`#111`) set on the root `<svg>` via `style="background:#111"`.
- **Rails:** a single vertical left power rail, thin light-gray stroke (`#e8e8e8`, width ~1.4). (A right rail is optional — the reference style omits it.)
- **Wires:** thin light-gray lines (`#e8e8e8`, width ~1.4).
- **Step numbers:** gray (`#888`), placed just left of each rung's start, at the rail.
- **Contacts:** two short vertical bars for the two "posts."
  - **Normally open (NO):** two parallel vertical bars `| |`.
  - **Normally closed (NC):** two vertical bars with a diagonal slash through them `|/|`.
  - Device label sits **above** the contact in light blue (`#cfe3ff`).
- **Coils:** the **double-circle** symbol `○○` — two small open circles side by side (stroke `#5aa0ff`, no fill), with the device name to the right in blue (`#5aa0ff`).
- **Y outputs (lamp/motor):** drawn as a second double-circle coil on the same rung, in green (`#4cd08a`) to distinguish outputs from relays, with the Y label to its right, also green.
- **Self-hold branch:** drawn as a parallel branch **below** the start contact — a wire dropping down from the rung, through the relay's own NO contact, back up to rejoin after the start contact. This is what latches the relay.

### Fonts and classes

Use a monospace font (`Consolas, 'DejaVu Sans Mono', monospace`). Define these CSS classes inside a `<style>` block in the SVG:

```
.rail{stroke:#e8e8e8;stroke-width:1.4;fill:none}
.wire{stroke:#e8e8e8;stroke-width:1.4;fill:none}
.lbl{font-family:Consolas,monospace;font-size:14px;fill:#cfe3ff}   /* contact device labels */
.dev{font-family:Consolas,monospace;font-size:14px;fill:#5aa0ff}   /* coil (M) labels */
.out{font-family:Consolas,monospace;font-size:14px;fill:#4cd08a}   /* Y output labels */
.step{font-family:Consolas,monospace;font-size:13px;fill:#888}     /* step numbers */
.coil{stroke:#5aa0ff;stroke-width:1.4;fill:none}                    /* M coil circles */
.ocoil{stroke:#4cd08a;stroke-width:1.4;fill:none}                   /* Y output circles */
```

## Standard geometry (keep rungs uniform)

Lay every rung out on the same grid so the diagram reads as one repeating shape:

- Left rail at `x=70`.
- Start contact posts at `x=150` and `x=172`; contact label centered at `x=161`, ~15px above the rung line.
- A second in-series contact (e.g. a reset NC) starts ~78px further right (posts at `x=250`/`x=272`).
- Main rung wire runs from the last contact out to the coil near `x=620`–`x=655`.
- Coil circles centered around `cx=627` and `cx=641` (M); optional Y output circles around `cx=685`/`cx=699`.
- Self-hold branch drops from `x=110` down ~42px, through a contact at the same `x=150`/`x=172` posts, and returns to the rung at `x=210`.
- Rung vertical spacing: ~106px between successive rungs (adjust as needed to fit labels).
- Contact bars are ~30px tall (e.g. from `y-15` to `y+15` around the rung line).

## Drawing an NO vs NC contact

For a rung line at height `y`, with posts at `xL` and `xR`:

- **NO:** two vertical bars — `<line x1=xL y1=y-15 x2=xL y2=y+15/>` and `<line x1=xR y1=y-15 x2=xR y2=y+15/>`.
- **NC:** same two bars, plus a diagonal slash — `<line x1=xL y1=y-15 x2=xR y2=y+15/>`.

## Drawing a coil

Two open circles just before the right end of the rung:
```
<circle class="coil" cx="627" cy="{y}" r="6"/>
<circle class="coil" cx="641" cy="{y}" r="6"/>
<text class="dev" x="657" y="{y+5}">M2</text>
```
For a Y output on the same rung, continue the wire past the M coil and add a green double-circle with an `.out` label.

## Workflow

1. Understand the circuit: identify inputs (X), relays (M), outputs (Y), and how each relay latches and hands off. If the user uploaded a screenshot, transcribe it faithfully first.
2. If there are Y outputs, list them with descriptions at the top of the diagram.
3. Silently load the diagram design module, then render one inline SVG in the dark form above.
4. Keep every rung the same uniform shape (start contact + self-hold branch + coil).
5. In prose (outside the SVG), briefly explain the circuit in relay terms and flag anything the user should verify. Offer to extend, restyle, or export as a file if useful.

## Common relay patterns to reuse

- **Latch / self-hold:** start contact in parallel with the relay's own NO contact, both feeding the coil. A separate NC contact in series drops the latch (stop / reset).
- **Start-stop:** `X_start` (NO) parallel with `M` (NO self-hold), in series with `X_stop` (NC), driving `M`; `M` then drives a `Y` motor output.
- **Ring counter / sequencer:** a chain where each relay's NO contact starts the next relay, each relay self-holds, and the final relay's NC contact breaks the first rung to reset the chain. Each relay can drive its own Y lamp/motor to make a chaser.
  - **Anti-run-ahead (count one step per press):** A naive chain where every rung is gated by the same button relay will race to the last step the instant the button is held, because all rungs are live at once. To make it advance exactly one step per press-and-release, gate the steps with *alternating button states* using the pushbutton's own two contacts — no extra device needed:
    - Odd steps (M1, M3, …) include the button's **NO** contact in series (advance only while **pressed**).
    - Even steps (M2, M4, …) include the button's **NC** contact in series (advance only while **released**).
    - Each relay still self-holds so it stays latched once on. Because each relay is gated by the *opposite* button state from the one before it, the next step is physically locked out until the button changes state — so holding the button freezes the chain on the current step instead of running ahead. One full press-and-release moves it one step.
    - Use only the pushbutton (X) and relays (M) with ordinary NO/NC contacts. Do NOT invent extra device letters like "MR" for the released sense — the button's NC contact is the released sense.
  - **Physical contact-count limit (design for what's buildable, not just fewest relays):** A real pushbutton typically has only ONE contact block: 1 NO + 1 NC. You cannot tap the button's NO (or NC) contact in more than one rung. So the "fewest relays" version of the anti-run-ahead counter — where each step rung taps `X0` NO or `X0` NC directly — looks smaller on paper but is **unbuildable**, because odd steps need `X0` NO in several rungs and even steps need `X0` NC in several rungs, exceeding the button's two contacts.
    - **Recommended default — two sensing relays:** Use the button's single NO to drive one relay ("pressed", e.g. `M0`) and its single NC to drive a second relay ("released", e.g. `M5`). The button now switches only two coils, within its contact budget. Relays come with multiple contact sets, so `M0` and `M5` supply as many gating contacts as the whole chain needs. Gate odd steps with the pressed relay (`M0`), even steps with the released relay (`M5`).
    - This is why the sensing relays are not waste: they exist precisely to overcome the button's contact shortage. "Most compact" for a real build means the fewest relays that is actually **wireable given each device's available contacts**, not the fewest coils on paper.
    - Give the released-sensing relay a proper `M` number (e.g. `M5`) — never a nickname.
- **Interlock:** two relays each wired with the other's NC contact in series, so only one can be energized at a time.
- **Toggle / alternate-action (one button turns Y0 on, next press off):** In **pure relays there is no scan**, so you cannot make a pulse from `trigger AND NOT latch` where both relays energize off the same instant — they switch simultaneously and race (a design that only "works" under a PLC scan model is NOT a valid relay circuit). Instead, separate the two events using the button's own mechanical motion: a pushbutton's NO and NC contacts are never closed at the same time (dead-band while it travels), so **capture on press, transfer on release**. Simulation-verified pattern, plain M-numbers from M0:
  - `M0` = armed: set by `X0` NO (press), self-holds, hold broken by the transfer `M1`. Draw as: set contact `X0` NO to coil `M0`; hold branch `M0` NO in series with `M1` NC.
  - `M1` = transfer: `M0` NO in series with `X0` NC (released) → `M1`. Fires only after the button is let go, so it can never coincide with the press.
  - `Y0` = toggle memory: set path `M1` NO · `Y0` NC → `Y0`; hold path `Y0` NO · `M1` NC → `Y0`. Each transfer flips `Y0`.
  - Behavior: the flip happens on release; holding the button does nothing; no simultaneous-switching race because press (NO) and release (NC) are physically exclusive.
  - When simulating, model it as pure combinational settle with the button passing through PRESS → dead → RELEASE → dead phases (NO and NC never both true). Do NOT use a one-scan lag on any relay — that lag is a PLC artifact and hides real relay races.

## Example: ring counter rung (M2 driven by M1, self-held, driving lamp Y2)

```
Rung: [ M1 NO ]---------------------( M2 )--( Y2 )
       |                        |
       +--[ M2 NO self-hold ]---+
```
Rendered: M1 NO start contact at x=150/172, wire out to the M2 double-circle coil near x=627, then continue to a green Y2 double-circle output; a self-hold branch below carries M2's own NO contact back to the rung.

## Example: anti-run-ahead 4-step counter (one step per press)

Each step is gated by the button's alternating contact state so a held button can't race the chain to the end:

```
0: [ X0 NO ]------------------------------( M0 )
1: [ M0 NO ][ M4 NC ][ X0 NO(pressed) ]---( M1 )--( Y1 )
      +--[ M1 NO self-hold ]--+
2: [ M1 NO ][ X0 NC(released) ]-----------( M2 )--( Y2 )
      +--[ M2 NO self-hold ]--+
3: [ M2 NO ][ X0 NO(pressed) ]------------( M3 )--( Y3 )
      +--[ M3 NO self-hold ]--+
4: [ M3 NO ][ X0 NC(released) ]-----------( M4 )--( Y4 )
      +--[ M4 NO self-hold ]--+
```

M1's rung carries the `M4` NC reset contact so that when M4 turns on it drops the chain and the next press wraps back to M1. Odd steps use `X0` NO (pressed), even steps use `X0` NC (released). Only X and M devices with NO/NC contacts — no invented names.

## Example: buildable 4-step counter with a standard pushbutton (recommended default)

Because a real pushbutton has only 1 NO + 1 NC contact, the direct-tap version above is not wireable. Instead, sense the button once with two relays and gate the chain from those:

```
0: [ X0 NO ]-------------------------( M0 )     button NO = pressed sense
1: [ X0 NC ]-------------------------( M5 )     button NC = released sense
2: [ M0 NO ][ M4 NC ]----------------( M1 )--( Y1 )
      +--[ M1 NO self-hold ]--+
3: [ M1 NO ][ M5 NO ]----------------( M2 )--( Y2 )
      +--[ M2 NO self-hold ]--+
4: [ M2 NO ][ M0 NO ]----------------( M3 )--( Y3 )
      +--[ M3 NO self-hold ]--+
5: [ M3 NO ][ M5 NO ]----------------( M4 )--( Y4 )
      +--[ M4 NO self-hold ]--+
```

The button only switches `M0` and `M5`, so its single NO and single NC are enough. `M0` (pressed) gates the odd steps and `M5` (released) gates the even steps, giving the same anti-run-ahead behavior while staying buildable. `M4` NC in rung 2 wraps the chain back to the start. This uses more relays than the paper-minimal version but is the fewest that a normal pushbutton can actually drive — prefer it as the default for press-counted sequencers.
