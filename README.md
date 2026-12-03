# Keyboard Event Checker

A web page that shows the `key`, `keyCode` and `code` values for any key you press, useful when writing keyboard shortcuts.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/status-learning%20project-lightgrey?style=flat)

**Live demo:** https://parthu0030.github.io/keyboard-event-checker/

## Overview

A plain JavaScript project that listens for `keydown` events on the window and renders the event
details in a table. Dark theme, responsive down to mobile widths.

## Features

- Shows `event.key`, `event.keyCode` and `event.code` for the last key pressed
- Displays "Space" for the space bar instead of a blank cell
- Responsive layout (`@media` breakpoint at 600px)

## Run locally

```bash
git clone https://github.com/parthu0030/keyboard-event-checker.git
cd keyboard-event-checker
open index.html        # macOS; or double-click index.html
```

## Notes

`keyCode` is deprecated in modern browsers; it is shown for comparison with the recommended
`key` and `code` properties.

## What I learned

- Global event listeners and the `KeyboardEvent` object
- The difference between `key` (character produced) and `code` (physical key)
- Rendering dynamic HTML with template literals

---

Built by **Parth Panchal** · [GitHub](https://github.com/parthu0030) · [LinkedIn](https://www.linkedin.com/in/panchal-parth-5414b6320)
