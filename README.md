# Fluxion

**1st Place solution for the INDEXO challenge at FinQuest Coopetition 2026.**

> Third pillar pension plans that fit real life.

---

## Problem

Traditional fixed monthly pension contributions stay the same regardless of how your month actually went. They ignore income fluctuations, ignore higher spending months, and create unnecessary financial pressure when cash flow is tighter.

## Solution

**Fluxion** integrates directly into the INDEXO mobile banking app using existing banking data and rule based financial calculations:

1. **Salary day trigger:** Detects incoming salary and compares it against the previous month's spending.
2. **Dynamic floor & ceiling:** Calculates a tailored 3rd pillar contribution amount within the user's personal minimum and maximum bounds.
3. **Push notification to invest:** Sends a timely push notification on salary day proposing the calculated contribution.
4. **Full user control:** Opens directly to a pending contribution review screen with an interactive slider so the user can adjust the amount, confirm in one tap, or skip.

---

## What's Inside

- **Interactive iOS Mobile Prototype** (`index.html`, `app-entry.jsx`, `home.jsx`, `fluxion-pending.jsx`, `ios-frame.jsx`, `build.mjs`): Full clickable mobile banking flow covering the home screen, salary day push notification, pending contributions list, and adjustable slider screen.
- **Pitch Deck** (`presentationV2/`): Complete animated presentation deck with embedded mobile flow videos.

## Running Locally

Open `index.html` (interactive prototype) or `presentationV2/index.html` (pitch deck) via any local static server:

```bash
npx serve .
```

## Team

Built by [Kristofers Sondors](https://github.com/KristofersSondors), [eedvardss](https://github.com/eedvardss), and [Kristerooo](https://github.com/Kristerooo) for FinQuest Coopetition 2026.
