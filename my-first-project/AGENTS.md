# Repository Guidelines

## Project Structure & Module Organization
- Keep application logic under `src/`, grouped by agent or service (`src/matcher/`, `src/router/`).
- Place reusable utilities in `src/lib/` and clearly document assumptions in module docstrings.
- Store automated tests in `tests/` mirroring the `src/` hierarchy (e.g., `src/matcher/handler.ts` → `tests/matcher/handler.test.ts`).
- Put sample assets or prompts in `assets/` and update `README` entries if new resources are added.
- Any architecture notes or decision records belong in `docs/` (`docs/adr-0001.md`, `docs/agents.md`).

## Build, Test, and Development Commands
- `npm install` — install Node.js dependencies (run after cloning or when `package.json` changes).
- `npm run dev` — launch the local development server with fast rebuilds.
- `npm run build` — produce the optimized production bundle in `dist/` (must succeed before opening a PR).
- `npm test` — execute the automated test suite; add `-- --watch` while iterating locally.
- `npm run lint` — enforce formatting and static-analysis rules; fix violations before pushing.

## Coding Style & Naming Conventions
- Use TypeScript with 2-space indentation and trailing commas where valid.
- Prefer descriptive file names using kebab-case (`session-manager.ts`) and PascalCase for exported classes (`SessionManager`).
- Keep functions pure when possible; document side effects via concise comments directly above the block.
- Format code with `eslint` + `prettier` (`npm run lint -- --fix`) to maintain consistent style.

## Testing Guidelines
- Write unit tests with Jest in `tests/`; name files `*.test.ts`.
- Cover new modules with happy-path, error-path, and edge-case scenarios; target ≥85% statement coverage (`npm test -- --coverage`).
- Use factories or fixtures from `tests/utils/` to avoid duplicated setup; snapshot tests only for stable outputs.

## Commit & Pull Request Guidelines
- Follow Conventional Commits (`feat: add matcher routing`, `fix: handle expired tokens`).
- Squash work-in-progress commits locally before opening a PR; each PR should address one logical change.
- Include a clear summary, linked issue ID, test evidence (`npm test` output), and screenshots for UI updates.
- Request review from at least one maintainer and ensure CI is green before merge.

## Security & Configuration Tips
- Store secrets in `.env.local`; never commit them. Reference keys via `process.env.MY_SECRET`.
- Review dependencies regularly (`npm audit`) and document threat considerations in `docs/security.md` when relevant.
