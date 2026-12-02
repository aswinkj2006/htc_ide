<p align="center">
  <img src="assets/readme/hero.svg" alt="Hunt the Code IDE — Browser Debugging Competition Platform" width="100%" />
</p>

<p align="center">
  <strong>Browser-based debugging competition IDE with Ace Editor, Godbolt remote compilation, and Supabase round synchronization.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/HTML5-Static%20App-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/Supabase-Sync-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/htc_ide" alt="Last Commit" />
</p>

---

## Overview

**Hunt the Code (`htc_ide`)** is a single-page browser IDE built for timed multi-round debugging competitions. Participants unlock buggy code challenges using access codes (`HTC-XXXXXX-YY`), edit solutions in **Ace Editor** (`C/C++`, `Java`, `Python`), execute code remotely via the **Godbolt Compiler Explorer** API, and advance from Round 1 to Round 2 with live capacity polling backed by **Supabase**.

## Features

- **Bundled Ace Editor (`ace/`)**: Syntax highlighting and `tomorrow_night_blue` theme for C/C++, Java, and Python.
- **Remote Code Execution**: Compiles and runs participant submissions via the Godbolt Compiler Explorer executor API.
- **Two-Round Competition Flow**: Access-code gate (`HTC-XXXXXX-YY`), Round 1 global capacity polling (5-second interval), Round 2 qualifier lobby, and persistent round timer.
- **Supabase Live Backend**: Tracks submissions and round capacity limits.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Code Editor | Ace Editor (`ace/ace.js`, `mode-c_cpp.js`, `mode-java.js`, `mode-python.js`) |
| Execution & Sync | Godbolt Compiler Explorer API, Supabase JS v2 |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/htc_ide.git
cd htc_ide
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Project Structure

```text
├── ace/                 # Bundled Ace Editor core, language modes & theme
├── assets/readme/       # README hero SVG
└── index.html           # Complete SPA, styles, challenge bank & judge logic
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
