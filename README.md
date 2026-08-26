# ☕ Brew&Automaton — Smart Coffee Vending Machine Using a DFA

A premium, single-page web app where **every button press is a Deterministic
Finite Automaton (DFA) transition.** It looks and feels like a commercial
product, but underneath it is a rigorous, table-driven automaton you can
inspect, step through, and replay — built for Theory of Computation (TOC)
coursework, vivas, and portfolio demos alike.

---

## 🌐 Live Demo

👉 [Try the Live Demo](https://ashumulik06.github.io/CoffeeVending-DFA/)

## 📂 GitHub Repository

👉 [View Source Code](https://github.com/ashumulik06/CoffeeVending-DFA)

## 1. Project Overview

The app pairs a realistic coffee vending machine (left panel) with a live
DFA visualizer (right panel). Insert coins, pick a coffee, and hit **Buy** —
each action is fed to the automaton as an input symbol, and you watch the
state glow move across the diagram in real time. A full transition table,
formal definition, transition log, and step-by-step replay make the
underlying computation completely transparent.

## 2. Objectives

- Demonstrate a real DFA (not a toy diagram) driving an interactive system.
- Make abstract TOC concepts — states, alphabet, transition function, accept
  states — tangible through a relatable, everyday machine.
- Ship a UI polished enough to demo in a viva or a portfolio without looking
  like a bare-bones class assignment.

## 3. Theory

### 3.1 DFA Definition

A Deterministic Finite Automaton is a 5-tuple:

```
M = (Q, Σ, δ, q₀, F)
```

| Symbol | Meaning in this project |
|---|---|
| **Q** | The finite set of states: `q0, q5, q10, …, q100` (amount inserted, in steps of ₹5, capped at ₹100 so Q stays finite) plus three special states `qAccept`, `qError`, `qDead`. |
| **Σ** | The input alphabet: `{ 5, 10, 20, invalid, BUY, RESET }` — every coin, button, and demo token the user can feed the machine. |
| **δ** | The transition function. See `js/dfa.js` for the full, commented implementation. |
| **q₀** | The start state, `q0` — ₹0 inserted. |
| **F** | The accept states, `{ qAccept }` — reached only when a `BUY` is read while the balance is ≥ the selected coffee's price. |

Informally:

```
δ(q_amt, "5"/"10"/"20") = q_min(amt + coin, 100)
δ(q_amt, "BUY")         = qAccept   if amt ≥ price
                        = qError    otherwise
δ(q_amt, "invalid")     = qDead                     (trap state)
δ(*, "RESET")           = q0
δ(qDead, x ≠ RESET)     = qDead                     (dead states never escape except by RESET)
```

### 3.2 Formal Language Representation

The language accepted by the machine is:

```
L(M) = { w ∈ Σ* | w drives M from q0 to qAccept }
```

In plain English: **L(M) is exactly the set of coin-and-button sequences
that end in a successful purchase.** Any string that runs out of coins, hits
`BUY` too early, or contains an `invalid` token is rejected (it never
reaches `qAccept`).

Because `Σ` is finite and `Q` is finite (thanks to the ₹5-step, ₹100-cap
quantisation), this is a mathematically valid DFA — not an approximation.

## 4. Features

- **Realistic vending machine**: animated cup, steam, coin slot, LCD-style
  amount screen, payment progress bar, machine glow.
- **Five coffee types** (Espresso ₹30 → Mocha ₹80), each with an online
  image, name, price, and description.
- **Coin handling**: ₹5 / ₹10 / ₹20 inputs, animated coin flight into the
  slot, invalid-token detection with a `qDead` trap and auto-recovery.
- **Purchase flow**: cup fill + steam animation, success chime, confetti,
  automatic change return with a coin-by-coin animation, automatic reset.
- **DFA Learning Panel**: live SVG diagram (states glow blue/green/red for
  current/accept/error), full transition table with the active row and
  cell highlighted, a running transition log, and a formal-definition card
  that updates as you play.
- **Step-by-step simulation**: Previous / Next / Auto Play replay of every
  transition recorded so far, each with a plain-English explanation.
- **Machine features**: multiple coin inputs, change return, invalid coin
  detection, insufficient-balance handling, automatic + manual reset,
  30-second inactivity timeout with countdown and automatic refund, demo
  mode (fully automated purchase loop), transaction history (export /
  clear), and a live statistics dashboard.
- **Bonus UX**: light/dark mode, mute toggle, fullscreen mode, keyboard
  shortcuts (press `?` in-app for the list), toasts, ripple buttons, splash
  screen, ambient background particles, and a fully responsive layout.

## 5. Folder Structure

```
Coffee-Vending-DFA/
│
├── index.html
│
├── css/
│     style.css         → design tokens, layout, components
│     animation.css      → keyframes & motion classes
│     responsive.css     → breakpoints for tablet/mobile
│
├── js/
│     dfa.js             → the DFA engine (states, Σ, δ, formal definition)
│     vending.js         → coffee menu, purchase/change logic
│     animation.js       → coin flight, cup fill, confetti, toasts, particles
│     history.js         → transaction history (render/export/clear)
│     timeout.js         → 30s inactivity watchdog
│     sound.js           → sound effect playback + mute
│     visualization.js   → SVG diagram, transition table, log, replay
│     app.js             → wires everything together
│
└── README.md
```

No `assets/` folder is used — every coffee image, font, icon, and sound is
loaded from a public CDN or direct URL, so the project runs with **zero
manually downloaded files**.

## 6. External Resources Used

- **Fonts**: Google Fonts — Fraunces (display), Manrope (body), JetBrains
  Mono (formal notation / data).
- **Icons**: Font Awesome 6 via cdnjs.
- **Coffee images**: direct Unsplash image URLs.
- **Sound effects**: Google's public `actions/sounds` library.

## 7. Installation

No build step, no dependencies. Just:

```bash
git clone <this-repo>
cd Coffee-Vending-DFA
```

Then open `index.html` in any modern browser (or serve it with a static
server, e.g. `npx serve .`), since it needs no bundler, framework, or
package manager.

## 8. Usage

1. Pick a coffee from the menu (or press `1`–`5`).
2. Insert coins with the ₹5 / ₹10 / ₹20 buttons (or `Q` / `W` / `E`).
3. Watch the DFA diagram on the right glow along with your inputs.
4. Press **Buy Coffee** (`B`) once the progress bar is full.
5. Use **Previous / Next / Auto Play** to replay the recorded transitions,
   or open **Demo Mode** to watch the whole cycle run itself.
6. Toggle dark mode (`D`), mute (`M`), or fullscreen (`F`) any time.

## 9. Future Scope

- Extend the automaton to an **NFA-to-DFA** teaching mode for coin-order
  ambiguity.
- Persist transaction history and statistics across sessions.
- Add a printable "DFA proof sheet" auto-generated from the recorded tape.
- Support multiple simultaneous machines with a shared automaton library.

## 10. Contributors

Built as an academic demonstration project combining Theory of Computation
with a modern, production-style front end.

## 11. License

Released for educational use. Coffee images, fonts, icons, and sounds
remain the property of their respective providers (Unsplash, Google Fonts,
Font Awesome, Google's sound library) and are used here under their public
usage terms.
