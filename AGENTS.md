# Repository Guidelines

## Project Structure & Module Organization

This is a Next.js 16, React 19, and TypeScript app for interactive solutions to *Exercises for Programmers*. Route pages live in `src/app`, grouped by chapter and exercise slug, for example `src/app/07-data-structures/35-picking-a-winner/page.tsx`. Shared UI components live in `src/components`, with component props kept in adjacent `*.types.ts` files. Exercise prompt content is stored as Markdown under `public/exercises/<chapter>/<exercise>.md`. Global styling is in `src/app/semantic.css`, with Semantic UI React and styled-components used for UI.

## Build, Test, and Development Commands

Use pnpm; the repo pins `pnpm@12.26.0`.

- `pnpm install`: install dependencies.
- `pnpm dev`: start the local Next.js development server.
- `pnpm build`: create a production build and catch route/type integration issues.
- `pnpm start`: run the production server after a successful build.
- `pnpm lint`: run ESLint using Next.js core-web-vitals and TypeScript rules.
- `pnpm test`: run Jest unit tests.
- `pnpm test:watch`: run Jest in watch mode while developing.
- `pnpm commit`: create a Conventional Commit through Commitizen.

## Coding Style & Naming Conventions

Write TypeScript and React function components. Follow the existing style: two-space indentation, double quotes, semicolons, named props interfaces/types in adjacent `*.types.ts` files, and default exports for page/component files where already used. Keep exercise route folders numeric and slugged, matching the Markdown file name, such as `48-grabbing-the-weather`. Prefer Semantic UI React components for layout consistency before introducing new UI primitives.

## Testing Guidelines

Unit tests use Jest with React Testing Library and `@testing-library/jest-dom`. Run `pnpm test` for the suite, or `pnpm test:watch` while developing. Prefer user-facing queries such as `getByRole`, `getByText`, and `getByLabelText`. Colocate tests near the code they cover and name files `*.test.ts` or `*.test.tsx`. For changes, run `pnpm test`, `pnpm lint`, and `pnpm build` before opening a PR.

## Commit & Pull Request Guidelines

Commits follow Conventional Commits enforced by commitlint and Husky. Use examples like `fix: update weather route`, `feat: add exercise 58`, or `docs: update README`. Release automation treats `feat` as minor, `fix` as patch, and breaking changes as major. Pull requests should include a short description, linked issue when relevant, verification commands run, and screenshots or screen recordings for UI changes.

## Security & Configuration Tips

Do not commit `.env.local` or API keys. Exercises using external services require `OPENWEATHERMAP_API_KEY` and `OMDB_API_KEY` locally. Keep API access in `src/app/api/*/route.ts` server routes rather than exposing secrets to client components.

## Project Purpose

Interactive web app with solutions to "Exercises for Programmers" by Brian P. Hogan. 57 exercises across nine chapters (02–10), each implemented as a Next.js page.


## Environment Variables

Create `.env.local` with:
```
OPENWEATHERMAP_API_KEY=...   # Exercise 48
OMDB_API_KEY=...             # Exercise 50
```

Exercises 47 (ISS) and 49 (Flickr) hit public APIs and need no key.

## Architecture

**Tech stack**: Next.js 16 (App Router, Turbopack), React 19, TypeScript (strict), Semantic UI React 3 (beta), styled-components 6, `marked` (markdown rendering).

**Routing**: Exercise pages live at `src/app/[chapter]/[exercise-name]/page.tsx`. Chapter folders use numeric prefixes matching the book (e.g. `02-input-processing-and-output/`).

**All components and pages are `'use client'`** — React hooks are used throughout; there is no server-rendered exercise UI.

### Component hierarchy

- `Exercises` — category container; provides `color` and `folder` via `ExercisesContext` to children
- `Exercise` — reads context to build its `<Link href>` dynamically; uses `next/link`, not `Grid.Column as="a"`
- `Solution` — page wrapper; renders a back button (`useRouter().back()`) and an info icon that lazily fetches and renders a markdown problem statement into a modal on demand

`src/components/index.ts` re-exports all three; import from there.

### Exercise page pattern

Every exercise page follows the same structure:

1. Input state initialised to `""` (or `null` for numbers)
2. Output state initialised to `null`; rendered only after first submission
3. Calculations in the `onClick` handler, never during render
4. Constants (conversion factors, lookup tables) defined at module level
5. `.trim()` called in `onChange` so whitespace-only strings fail the empty-check guard
6. `parseFloat`/`parseInt` results checked with `isNaN`; domain errors (division by zero, invalid ranges) surface as user-facing messages, not crashes
7. Multi-field forms store state as an object and use `event.target.name` to update fields

### Markdown loading

Exercise pages pass a path like `/exercises/02-.../01-....md` to `<Solution>` via the `markdown` prop. On first icon click, `Solution` fetches the file, parses it with `marked` using a custom `Renderer`, and displays HTML via `dangerouslySetInnerHTML`. The renderer rewrites relative image `src` values to `/exercises/{chapter}/` so assets resolve correctly.

### API routes

Four routes under `src/app/api/` proxy external services for chapters 09–10:

| Route | External API | Upstream fetch revalidation | Auth |
|---|---|---|---|
| `/api/weather` | OpenWeatherMap | 5 min | `OPENWEATHERMAP_API_KEY` env or `key` query param (takes precedence) |
| `/api/movie` | OMDB | 1 hour | `OMDB_API_KEY` env or `key` query param (takes precedence) |
| `/api/flickr` | Flickr public feed | 1 min | none |
| `/api/whos-in-space` | Open Notify | 1 min | none |

OMDB error handling checks both HTTP status and `data.Response === "False"`.

### Semantic UI CSS

CSS is kept as a local file at `src/app/semantic.css` (with fonts/images under `src/app/themes/`), not imported from the `semantic-ui-css` npm package. The npm package's minified CSS contains a selector that Turbopack's strict CSS parser rejects.

### Package manager

`pnpm-workspace.yaml` allows build scripts for `sharp` and `unrs-resolver` and permits React 19 for peer dependencies such as Semantic UI React.

### Other notes

- Path alias `@/*` → `src/*`
- Component prop types in co-located `.types.ts` files
- `next.config.mjs` enables the styled-components SWC compiler and React strict mode
- Semantic UI `Grid` layouts use `stackable` and `doubling` for responsive behaviour
- Public markdown files live in `public/exercises/{chapter}/`
