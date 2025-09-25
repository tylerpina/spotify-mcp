# Repository Guidelines

## Project Structure & Module Organization
The TypeScript source lives in `src/`. `src/index.ts` bootstraps the MCP server, wires transports, and pulls shared settings from `src/config/`. Tools are grouped by domain under `src/tools/` (e.g., `playlists/`, `browse/`, `context/`), with shared helpers in `src/utils/` and typed contracts in `src/types/`. User-facing strings and prompt templates reside in `src/prompts/`, while `src/resources/` holds static data. Generated artifacts are emitted to `build/` by the TypeScript compiler; avoid editing them directly. Version metadata is refreshed by `scripts/generate-version.js` during `npm run build`.

## Build, Test & Development Commands
- `npm run dev`: Rebuilds on change via Nodemon and restarts the MCP server locally.
- `npm run build`: Runs `tsc`, outputs to `build/`, and normalizes permissions on `build/index.js`.
- `npm start`: Executes the compiled server from `build/index.js`.
- `npm run lint` / `npm run lint:fix`: Apply ESLint with TypeScript rules, import sorting, and unused-import pruning.
- `npm run format`: Enforce Prettier defaults across the repo.
- `npm run test` / `npm run test:run`: Execute Vitest in watch or CI mode.

## Coding Style & Naming Conventions
Code is written in modern TypeScript using ES modules. Prettier enforces 2-space indentation, single quotes, and trailing commas where valid. Name modules and directories in `kebab-case`, use `camelCase` for functions/variables, `PascalCase` for classes/types, and `UPPER_SNAKE_CASE` for constants such as `MCP_SERVER_NAME`. Keep imports sorted (respecting `eslint-plugin-simple-import-sort`) and strip unused symbols before submitting. Prefer async/await and small, focused tool handlers.

## Testing Guidelines
Vitest powers unit and integration tests. Place specs alongside implementation files as `<name>.test.ts` or within adjacent `__tests__` folders. Exercise new tool handlers with mocked Spotify responses and environment guards. Run `npm run test:run` before raising a PR; add assertions that cover error paths (invalid env, auth failures) and happy flows alike.

## Commit & Pull Request Guidelines
Follow the existing Conventional Commit vocabulary (`feat:`, `chore:`, `fix:`, etc.) observed in `git log`. Each commit should capture a coherent change set and mention ticket IDs when relevant. PRs must summarize behavior changes, list testing evidence (command outputs or screenshots for new flows), and link to any tracked issues. Highlight impacts on `src/tools/` contracts and call out new environment variables.

## Security & Configuration Tips
Store Spotify credentials in `.env` (see `README.md`) and never commit secrets. Validate `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, and `SPOTIFY_REDIRECT_URI` locally before publishing. When debugging auth, use `npm run dev` so regenerated builds pick up refreshed tokens without manual restarts.
