# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Kanban Project

## Business Requirements

- Single-board Kanban project management web app (MVP only)
- 5 fixed columns, each renameable
- Cards have title and details only
- Drag and drop to move cards between columns
- Add and delete cards; no archive, search, or filter
- Opens with dummy data pre-populated
- Priority: slick, professional UI/UX over feature breadth

## Color Scheme

- Accent Yellow: `#ecad0a` — highlights, accent lines
- Blue Primary: `#209dd7` — links, key sections
- Purple Secondary: `#753991` — submit buttons, important actions
- Dark Navy: `#032147` — main headings
- Gray Text: `#888888` — supporting text, labels

## Coding Standards

- Use latest library versions with idiomatic patterns
- No over-engineering: simplest working solution, no defensive code for impossible cases
- No emojis anywhere in code, UI, or docs

## Development Commands

All commands run from `frontend/`:

```bash
npm run dev       # start dev server at localhost:3000
npm run build     # production build
npm run lint      # ESLint
npm test          # Jest unit tests
npm run test:e2e  # Playwright integration tests
```

Run a single Jest test file:
```bash
npx jest path/to/file.test.ts
```

Run a single Playwright test:
```bash
npx playwright test path/to/file.spec.ts
```

## Architecture

The app lives entirely in `frontend/` as a Next.js client-rendered app (no server components or API routes needed).

**State**: All board state lives in a single React context (`BoardContext`) — columns (with names) and cards (with title, details, column assignment, order). No persistence; initial state is seeded with dummy data.

**Drag and drop**: Use `@hello-pangea/dnd` (maintained fork of `react-beautiful-dnd`) for card dragging between columns.

**Key components**:
- `Board` — renders all 5 columns, wraps the DnD context
- `Column` — droppable area; header with inline rename; card list; add-card button
- `Card` — draggable; shows title; expands/opens modal for details; delete button
- `BoardContext` — provides state and dispatch for all mutations (rename column, add card, delete card, move card)

**Styling**: Tailwind CSS with the project color palette configured as custom tokens in `tailwind.config.ts`.

**Testing**: Jest + React Testing Library for unit tests on context logic; Playwright for end-to-end flows (drag and drop, rename, add/delete cards).
