# SORA Japanese Dining


[![Quality checks](https://github.com/mohamedeleiwa/sora-japanese-dining/actions/workflows/quality.yml/badge.svg)](https://github.com/mohamedeleiwa/sora-japanese-dining/actions/workflows/quality.yml)

![SORA Japanese Dining](assets/images/sora.webp)

**Interactive menu and reservation experience** by [Mohamed Eleiwa](https://github.com/mohamedeleiwa).

[Live demo](https://mohamedeleiwa.github.io/sora-japanese-dining/) · [Portfolio](https://mohamedeleiwa.github.io/portfolio/)

Menu selection state, closed-day rules, seating constraints and a calm reservation flow.

> Concept project with a fictional brand and sample data. The interface and interaction logic are fully testable in the browser; no real order, booking or payment is processed.

## Features

- Interactive menu by category
- Persistent dish selection while browsing
- Closed-day reservation rules
- Counter seating limited to one or two guests
- Reservation review with selected menu total
- Responsive, keyboard-visible and reduced-motion-aware UI

## Decision log

- **Problem:** Menu and reservation usually live in separate worlds.
- **Decision:** The selected menu stays with the guest throughout booking.
- **Detail:** Real house rules are enforced before confirmation.

## Stack

HTML · CSS · JavaScript · Responsive Design · Local Storage where relevant

## Run locally

```bash
npm start
```

Then open the local address shown in the terminal. A static server is recommended so fonts and assets load consistently.

## Quality checks

```bash
npm test
```

The check validates JavaScript syntax, required document structure and local asset references. GitHub Actions runs it on every push and pull request.

## Project structure

```text
assets/css/      Typography, shared experience and project styles
assets/js/       Shared interaction helpers and project logic
assets/images/   Project imagery and mark
assets/fonts/    Bundled web fonts
scripts/         Dependency-free quality checks
docs/            Font licence texts
```

## Licence

MIT for the project code. Bundled fonts and third-party assets retain their own licences.
