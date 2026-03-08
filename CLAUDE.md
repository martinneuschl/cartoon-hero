# CLAUDE.md — AI Assistant Guide for cartoon-hero

## Project Overview

**cartoon-hero** is a website about a cartoon hero. The project is currently in its initial state with no source code yet — this is a greenfield project ready for development.

- **Repository:** martinneuschl/cartoon-hero
- **Primary branch:** `master`
- **Current state:** Initialized, no implementation yet

---

## Repository Structure

```
cartoon-hero/
├── README.md        # Project description
└── CLAUDE.md        # This file
```

No source code, dependencies, build system, or configuration files exist yet. All of those need to be created as part of development.

---

## Development Guidelines for AI Assistants

Since this project has no established codebase yet, follow these principles when helping build it out:

### Starting Development

Before writing code, clarify or infer:
1. **Technology stack** — The README implies a website, so frontend tech is expected (e.g., HTML/CSS/JS, React, Vue, Svelte).
2. **Backend needs** — Does it require a server/API, or is it a static site?
3. **Hosting target** — Static host (GitHub Pages, Netlify, Vercel) vs. server-hosted.

### Recommended Stack (if not specified)

For a simple cartoon hero website, a reasonable default is:
- **HTML/CSS/JavaScript** for a static site, or
- **React + Vite** if interactivity is needed
- **No backend** unless user data or APIs are required

### File Organization Conventions

When scaffolding, prefer this structure:

```
cartoon-hero/
├── public/              # Static assets (images, fonts, icons)
├── src/
│   ├── components/      # Reusable UI components
│   ├── pages/           # Page-level components or HTML files
│   ├── styles/          # CSS/SCSS files
│   └── main.js          # Entry point
├── index.html           # Root HTML (for Vite/static)
├── package.json
├── README.md
└── CLAUDE.md
```

### Code Conventions (to adopt when writing code)

- **Naming:** Use `kebab-case` for files and directories, `camelCase` for JS variables/functions, `PascalCase` for components/classes.
- **Formatting:** Prefer 2-space indentation for JS/HTML/CSS.
- **Comments:** Only add comments where logic is non-obvious. Avoid over-commenting.
- **Simplicity first:** This is a personal/fun project — avoid over-engineering. Keep solutions simple and focused.

---

## Git Workflow

- **Feature branches** follow the pattern: `claude/<description>-<id>`
- Always commit with clear, descriptive messages in the imperative mood (e.g., `Add hero image component`)
- Push to the designated feature branch, never directly to `master` without a PR

### Common Git Commands

```bash
# Create and switch to a feature branch
git checkout -b claude/<feature-name>

# Stage and commit
git add <files>
git commit -m "Descriptive commit message"

# Push branch
git push -u origin <branch-name>
```

---

## Environment Setup

No environment setup is required yet (no dependencies). Once a stack is chosen:

1. Install dependencies: `npm install` (or equivalent)
2. Start dev server: `npm run dev` (or equivalent)
3. Build for production: `npm run build`

Update this file with actual commands once the project is scaffolded.

---

## Key Reminders for AI Assistants

- **Read before editing** — Always read existing files before modifying them.
- **Don't over-engineer** — This is a personal project. Keep it simple.
- **No backend needed** (by default) — Assume static site unless told otherwise.
- **Update this file** whenever significant new structure, conventions, or tooling is added to the project.
- **Check the README** for any updates to project intent before starting work.
