# CLAUDE.md — AI Assistant Guide for ezekielgav.github.io

## Overview

This is a **personal GitHub Pages website** for the user `ezekielgav`. It is intentionally minimal: a single static HTML file served directly by GitHub Pages with no build tooling, frameworks, or dependencies.

- **Live URL**: https://ezekielgav.github.io
- **Tech stack**: Plain HTML (no CSS framework, no JS framework, no static site generator)
- **Deployment**: Automatic via GitHub Pages on push to `master`

---

## Repository Structure

```
ezekielgav.github.io/
├── index.html       # The entire website (single file)
└── CLAUDE.md        # This file
```

There are no subdirectories, no `_config.yml`, no `package.json`, no `Gemfile`, and no CI/CD workflows.

---

## Development Workflow

### Making changes

1. Edit `index.html` (or add new `.html` files for additional pages).
2. Preview locally by opening the file in a browser (`file:///path/to/index.html`) — no build step needed.
3. Commit and push to `master` to deploy.

### Deployment

GitHub Pages serves the `master` branch root directly. Pushing to `master` is the deployment step — there is no build pipeline.

```bash
git add .
git commit -m "Describe your change"
git push origin master
```

Changes go live within a minute or two after push.

---

## Key Conventions

- **No build step**: Do not introduce build tooling (webpack, bundlers, etc.) without explicit instruction. If a static site generator (Jekyll, Hugo) is needed, confirm with the user first.
- **Single file**: Keep new content in `index.html` unless the user asks for multi-page structure.
- **No external dependencies**: Avoid adding `package.json`, `Gemfile`, or other dependency manifests unless the user explicitly wants to add a framework.
- **Vanilla HTML**: Write standard, valid HTML. Do not add JavaScript or CSS unless asked.
- **External assets**: Currently an image is hotlinked from an external URL. Prefer hosting assets in the repo (e.g., an `assets/` or `images/` directory) for reliability, but do not change existing hotlinks without being asked.

---

## Current Content

`index.html` contains:
- An `<h1>` heading: "Ezekiel"
- A welcome paragraph: "Welcome to my website!"
- An embedded animated GIF from `content.codecademy.com`

The page has no `<head>`, no `<title>`, no CSS, and no `<!DOCTYPE html>` declaration. When making edits, you may add these for correctness if asked, but do not make unsolicited structural changes.

---

## Branch Strategy

- **`master`**: Production branch, directly served by GitHub Pages. Only push stable, working HTML here.
- Feature/task branches may be created for review (e.g., `claude/...`) before merging to `master`.

---

## What NOT to do

- Do not run `npm install`, `bundle install`, or any package manager commands — there are no dependencies.
- Do not create `node_modules/`, `.bundle/`, or similar directories.
- Do not add a `.gitignore` unless files that should be ignored actually exist.
- Do not refactor or reformat `index.html` beyond what is explicitly requested.
- Do not push directly to `master` without confirming with the user, since it triggers live deployment.
