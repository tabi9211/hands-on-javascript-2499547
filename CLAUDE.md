# CLAUDE.md — AI Assistant Guide for hands-on-javascript

This file provides context for AI assistants (Claude, Copilot, etc.) working in this repository.

## Project Overview

This is the exercise file repository for the LinkedIn Learning course **"Hands-On Introduction: JavaScript"** by Morten Rand-Hendriksen. It contains 28 lesson directories with progressive JavaScript exercises covering DOM manipulation, component patterns, and API integration.

**This repository does NOT accept pull requests.** See `CONTRIBUTING.md` for details.

---

## Repository Structure

```
hands-on-javascript-2499547/
├── .devcontainer/devcontainer.json   # GitHub Codespaces setup
├── .eslintrc.js                      # ESLint config (Standard + Prettier)
├── .github/
│   ├── workflows/main.yml            # "Copy To Branches" CI workflow
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE.md
├── .vscode/settings.json             # Editor settings (2-space indent, Prettier)
├── package.json                      # ESLint dev dependencies only
├── settings.js                       # OpenWeatherMap API key template
├── README.md
├── CONTRIBUTING.md
├── 01_01b/                           # Chapter 1, Lesson 1 — Beginning
├── 01_01e/                           # Chapter 1, Lesson 1 — End (solution)
├── 01_02b/ ... 03_05e/               # All other lessons (b=begin, e=end)
└── favicon.ico
```

### Lesson Directory Naming Convention

- Format: `[Chapter]_[Lesson][Suffix]`
- `b` suffix = **Beginning** (starter code for students)
- `e` suffix = **End** (completed solution)
- Example: `02_03b` = Chapter 2, Lesson 3, starter code

### Typical Lesson Contents

Simple lessons:
```
lesson/
├── index.html
├── script.js
├── style.css
└── favicon.ico
```

Complex lessons (with reusable components):
```
lesson/
├── index.html
├── script.js
├── style.css
├── data.js
├── components/
│   ├── Card.js
│   ├── Cardlist.js
│   └── cardlist.css
└── loader.css / toggle.css (optional)
```

---

## Technology Stack

- **Language:** Vanilla JavaScript (ES6+)
- **Module System:** ES Modules (`import`/`export`)
- **Linting:** ESLint with `eslint-config-standard` and `eslint-config-prettier`
- **Formatting:** Prettier (via VS Code format-on-save)
- **External API:** OpenWeatherMap (requires API key in `settings.js`)
- **Image Data:** Unsplash photo data embedded in `data.js` files
- **Dev Environment:** GitHub Codespaces (VS Code in browser)

---

## Code Conventions

All JavaScript in this repo follows these patterns:

### Modules
```js
// Named exports
export { functionName };
export default { key: value };

// Imports
import data from "./data.js";
import { Card } from "./components/Card.js";
```

### DOM Manipulation
```js
// Query selectors
const el = document.querySelector(".class-name");

// Setting HTML via template literals
el.innerHTML = `<article>${content}</article>`;
```

### Components
Components are plain functions that return HTML strings:
```js
// components/Card.js
const Card = ({ title, description }) => `
  <article>
    <h2>${title}</h2>
    <p>${description}</p>
  </article>
`;
export { Card };
```

### Data Patterns
- Data lives in `data.js` as a default export (array of objects)
- Components receive data via destructuring
- `Array.map()` is used to render lists of components

### Fetch / API
```js
// Promise chain pattern used throughout
fetch(url)
  .then((response) => response.json())
  .then((data) => { /* render */ })
  .catch((error) => console.error(error));
```

### Style Conventions
- 2-space indentation
- Single quotes for strings (enforced by ESLint Standard)
- No semicolons (Standard style)
- Trailing commas where valid

---

## Development Workflow

### Running the Project

There is no build step. Files are plain HTML/CSS/JS served directly.

1. Open any lesson folder in a browser via **Live Server** (VS Code extension)
2. Or open `index.html` directly in a browser (note: ES Modules require a server for CORS)

For GitHub Codespaces, the devcontainer auto-installs Live Server and sets `/docs` as the root. Use port forwarding to preview.

### Linting

```bash
# Install dependencies
npm install

# Lint all files
npx eslint .

# Lint a specific file
npx eslint 01_01b/script.js
```

### No Build / No Tests

- There is **no bundler** (no Webpack, Vite, Rollup, etc.)
- There is **no test framework** — `npm test` intentionally fails with an error message
- Do not add tests or build tooling unless explicitly requested

---

## API Configuration

The `settings.js` file at the root is a template for the OpenWeatherMap API key:

```js
export default {
  appid: [OpenWeatherAPIkey], // Replace with your actual key string
  units: "metric",
  location: "carpinteria,ca,us",
};
```

Lessons in chapter 3 that use weather data import from this file. Students must register at [openweathermap.org](https://openweathermap.org) to get a free API key.

---

## Key Concepts Covered by Chapter

| Chapter | Topics |
|---------|--------|
| 1 | DOM manipulation, template literals, responsive images (`srcset`), basic modules |
| 2 | Component patterns, destructuring, spread syntax, `Array.map()`, light/dark mode toggle, `aria-pressed`, `toLocaleString()` |
| 3 | Fetch API, `async`/`await`, OpenWeatherMap integration, dynamic DOM updates, error handling |

---

## AI Assistant Guidelines

When working in this repository:

1. **Match the existing style** — no semicolons, single quotes, 2-space indent, ES Modules.
2. **Keep it vanilla** — do not introduce frameworks (React, Vue, etc.), bundlers, or TypeScript unless explicitly asked.
3. **Preserve lesson structure** — beginning (`b`) files are starters; end (`e`) files are solutions. Do not merge or reorganize them.
4. **No test files** — this is a learning course; do not add Jest, Vitest, or other test frameworks.
5. **No build tooling** — files are served as-is; do not add `package.json` scripts beyond linting.
6. **`settings.js` is a template** — never commit a real API key to this file.
7. **ESLint must pass** — run `npx eslint .` before committing any JavaScript changes.
8. **Components are pure functions** — they take data and return HTML strings; keep them side-effect-free.
9. **Read the `e` (end) version** for reference when modifying a `b` (beginning) lesson — it shows the intended solution.
10. **Git branch** — development happens on `claude/claude-md-mmb336np5diuwhwi-R8QXs`; push only to that branch.
