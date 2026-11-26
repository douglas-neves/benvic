# Repository Guidelines

## Project Structure & Module Organization
This repository is a single `apps/web` Next.js app using the App Router. Route entry points live in `app/` (`app/page.tsx`, `app/layout.tsx`), shared UI in `components/`, decorative pieces in `components/decorations/`, static content catalogs in `data/`, and small helpers in `lib/`. Public assets such as logos, images, and videos live in `public/`. Avoid editing `.next/` or `.vercel/`; they are build output and local platform metadata.

## Build, Test, and Development Commands
Use `pnpm`, as defined by `packageManager`.

- `pnpm dev`: start the local dev server on `http://localhost:3000`
- `pnpm build`: create a production build
- `pnpm start`: run the production build locally
- `pnpm typecheck`: run TypeScript checks with `tsc --noEmit`

Run `pnpm typecheck` before opening a PR. If you change rendering, also validate the page manually in the browser.

## Coding Style & Naming Conventions
The codebase is TypeScript-first and uses React function components. Follow the existing style: 2-space indentation, semicolons, double quotes in TS/TSX, and Tailwind utility classes inline in JSX. Use `PascalCase` for component files and exports (`HeroSection.tsx`), `camelCase` for helpers, and keep content-only datasets in `data/*.ts`. Prefer the `@/` import alias over long relative paths.

## Testing Guidelines
There is no dedicated test runner configured yet. For now, treat `pnpm typecheck` as the minimum validation gate. When adding tests, place them near the feature or in a colocated `__tests__/` folder, and name files `*.test.ts` or `*.test.tsx`. Focus first on logic in `lib/` and data transformations; most UI changes should also include manual responsive checks.

## Commit & Pull Request Guidelines
Recent commits follow the pattern `ARQSFT-# | Short description`. Keep that format unless the team asks otherwise, for example: `ARQSFT-123 | Update hero messaging`. PRs should include a concise summary, linked issue or ticket, notes on any config or content changes, and screenshots or a short screen recording for visible UI updates.

## Security & Configuration Tips
Keep secrets in `.env.local` and never commit them. Store only browser-safe assets in `public/`. If you add new runtime configuration, document the required environment variables in `README.md` and keep server-only values out of client components.
