# Copilot Workspace Instructions

## Before Every Change
- [ ] `npm run lint` passes
- [ ] `npm run build` passes
- [ ] `npm test` passes

## Project
**Soc Ops** — social bingo game for in-person mixers. 5x5 board, find people who match the prompts, 5 in a row wins.
Stack: React 19 · TypeScript 5 (strict) · Tailwind CSS v4 · Vite 7 · Vitest · Node >= 22.12.0

## Key Files
| File | Role |
|---|---|
| `src/data/questions.ts` | question bank (`questions[]`, `FREE_SPACE`) — needs >= 24 entries |
| `src/types/index.ts` | domain types: `BingoSquareData`, `BingoLine`, `GameState` |
| `src/utils/bingoLogic.ts` | pure TS logic — no React imports; test everything here |
| `src/hooks/useBingoGame.ts` | all game state + `localStorage` (key `bingo-game-state`, bump `STORAGE_VERSION` on shape change) |
| `src/index.css` | Tailwind v4 `@import` + `@theme` tokens (`--color-accent`, `--color-marked`, …) |

## Conventions
- **Types** — all in `src/types/index.ts`; `interface` for shapes, `type` for unions; no `any`.
- **State** — never add `useState` to presentational components; hook exports `BingoGameState` + `BingoGameActions`.
- **Styling** — Tailwind v4 utility classes only; no inline styles, no CSS modules, no `tailwind.config.js`. See `.github/instructions/tailwind-4.instructions.md`.
- **Logic** — new rules go in `bingoLogic.ts` with a Vitest test; behaviour tests only.

## Scripts
```bash
npm run dev    # http://localhost:5173
npm run build  # tsc -b && vite build
npm run lint   # ESLint
npm test       # Vitest (single run)
```

## Deployment
Auto-deploys to GitHub Pages on push to `main` via `VITE_REPO_NAME` env var.
