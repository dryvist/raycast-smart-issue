# raycast-smart-issue

Raycast extension for AI-powered GitHub issue creation using local LLM inference.

## Critical constraints

1. **Worktrees required** — run `/init-worktree` before any work
2. **No direct main commits** — always work on a feature branch and open a PR to `main`
3. **Bun for dependencies** — use `bun install` (not npm); `bun.lock` is the lockfile
4. **Nix devShell** — `direnv allow` activates the Node.js 22 + Bun environment
5. **No npm** — use `bun run` for every package.json script

## Build and validation

```bash
bun install          # install dependencies (uses bun.lock)
bun run build        # ray build - compile the extension
bun run lint         # ray lint - ESLint + Prettier
bun run fix-lint     # ray lint --fix - auto-fix
bun run dev          # ray develop - link to Raycast with hot reload
```

## Architecture

TypeScript Raycast extension built on `@raycast/api` and `@raycast/utils`.

- `src/create-issue.tsx` - main form UI (repo, model, type, priority and size dropdowns plus idea text)
- `src/lib/core.ts` - orchestrator: parallel fetches, label resolution, issue creation
- `src/lib/github.ts` - GitHub API access via `@octokit/rest`
- `src/lib/llm.ts` - OpenAI-compatible client for the local LLM server
- `src/lib/prompt.ts` - prompt builder (system and user messages, XML-structured, few-shot)
- `src/lib/types.ts` - shared types (`GitHubIssue`, `LabelSet`, `Repo`, and others)

### Key patterns

- `useCachedPromise` from `@raycast/utils` for all async data (repos, labels, models)
- The model dropdown is populated from `/v1/models` plus `/running`; the loaded model is the default
- Label dropdowns are populated per repository via `getRepoLabels`
- Parallel fetches run through `Promise.all` in `createSmartIssue`
- Models emit reasoning that echoes the delimiters, so parse with `lastIndexOf`; the real output is last

### LLM integration

An OpenAI-compatible server on port 11434 loads and swaps the local models.

- `GET /running` - currently loaded model, used as the dropdown default
- `GET /v1/models` - all available models
- `GET /v1/chat/completions` - issue generation
- An empty model selection means "use whatever is currently loaded", which is fastest
- `buildPrompt` returns `{ system, user }` so the two message roles stay separate

## Dependencies

- `@raycast/api` - Raycast extension framework
- `@raycast/utils` - `useCachedPromise` and related helpers
- `@octokit/rest` - GitHub API client
