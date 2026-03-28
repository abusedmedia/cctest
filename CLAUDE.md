# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vite + React frontend landing page.

## Commands

```bash
npm install        # install dependencies
npm run dev        # start dev server (localhost:5173)
npm run build      # production build
npm run preview    # preview production build
npm run lint       # run ESLint
```

## Architecture

- `src/main.jsx` — entry point, mounts React app
- `src/App.jsx` — root component
- `src/components/` — reusable UI components
- `src/assets/` — static assets (images, fonts)
- `public/` — files served as-is (favicon, etc.)

## Stack

- Vite for bundling and dev server
- React for UI
- ESLint for linting (Vite default config)
