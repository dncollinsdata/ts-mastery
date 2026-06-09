# ts-mastery

A 6-week structured TypeScript curriculum with tutor-driven sessions, drills, and progress tracking.

## Curriculum Overview

| Week | Topic | Core Skills |
|------|-------|-------------|
| 1 | JS Fundamentals | Variables (`let`/`const`), functions, arrays, objects, loops |
| 2 | Functions & Array Methods | Arrow functions, `map`/`filter`/`reduce`, destructuring, spread |
| 3 | TypeScript Types | Annotations, interfaces, union types, optional fields, generics intro |
| 4 | Async & APIs | Promises, `async`/`await`, `fetch`, error handling, `Promise.all` |
| 5 | React + TypeScript Patterns | Typing props, `useState`, event types, `useRef`, children |
| 6 | Debugging & Shipping | Reading errors, type narrowing, refactoring, shipping checklist |

## How Sessions Work

Each session runs 20–30 minutes:

1. **Concept (5 min)** — tutor explains one idea with a minimal example
2. **Drills (15 min)** — 2–3 exercises of increasing difficulty; you write solutions in `week-N/drills/`
3. **Review + Exit Ticket (5 min)** — line-by-line code review, then one question from memory

Run a drill file:

```bash
npm run drill week-1/drills/my-drill.ts
```

Run type checker:

```bash
npm run check
```

Run tests:

```bash
npm run test
```

## Folder Structure

```
ts-mastery/
├── week-1/
│   ├── drills/       ← your solutions live here
│   └── notes.md      ← concept reference for the week
├── week-2/ ...
├── PROGRESS.md       ← session log updated after every session
├── CLAUDE.md         ← tutor rules governing every session
├── tsconfig.json
└── package.json
```

## Progress

See [PROGRESS.md](./PROGRESS.md) for session history, exit ticket scores, and weak spots to revisit.
