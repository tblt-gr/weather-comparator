# Contributing

## Branches

- `main` is the only long-lived branch; always branch from an up-to-date `main`
- Never push to `main` directly; every change goes through a pull request
- Naming: `feat/short-description`, `fix/short-description` or `chore/short-description`

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add weather forecast
fix: handle empty weather response
perf: cache city search results
ci: add lint step
chore: update dependencies
test: add weather service specs
docs: update README
```

All commit messages in English.

## Pull Requests

- Target branch: `main`
- The `CI gate` check must be green and the branch up to date with `main`
- Title follows conventional commit format
- Link the related issue in the PR description

### Merging

PRs are merged with **squash merge** only:

```bash
gh pr merge <number> --squash --delete-branch
```

## Releases

The version in `package.json` is authoritative and must match the release tag. The repository
owner releases from a clean, up-to-date `main`:

```bash
git switch main
git pull --ff-only
pnpm run release 1.13.13
```

After confirmation, `scripts/release.sh`:

1. Opens a `chore/release-vX.Y.Z` pull request that bumps `package.json`.
2. Waits for `CI gate`, then squash-merges the pull request.
3. Waits for `CI gate` on the merged commit.
4. Creates and pushes the signed tag `vX.Y.Z`.

If the script stops after the merge, run it again with the same version: it resumes from step 3.

The tag triggers the `Release` workflow, which checks that the tag matches `package.json`, that the
commit belongs to `main` and that its `CI gate` succeeded, then publishes the GitHub release. Never
create a release tag by hand and never move a published tag.

## Code style

- TypeScript strict mode is enabled; avoid `any` and prefer explicit domain types from
  `src/types` or the local module.
- Prettier is the source of truth: semicolons, double quotes, trailing commas where valid in
  ES5, 2-space indentation, LF line endings, and print width 100.
- Tailwind classes are formatted by `prettier-plugin-tailwindcss`; do not manually reorder them
  after formatting.
- React components are function components. Component files use PascalCase
  (`WeatherDashboard.tsx`, `CitySearch.tsx`) and export named components.
- Hooks use the `useXxx.ts` naming pattern (`useWeatherData.ts`, `useClimateNormals.ts`).
- Shared UI primitives in `src/components/ui` follow the shadcn-style lowercase file naming
  (`button.tsx`, `dropdown-menu.tsx`).
- Non-component domain modules use camelCase or established local names
  (`dateRange.ts`, `openMeteo.ts`, `weather-store.ts`). Match the surrounding folder convention
  instead of introducing a new one.
- Use the `@/` path alias for imports from `src`.
- Classes and React components: PascalCase. Functions, variables, hooks, stores, and props:
  camelCase.
- Tests live next to the code they cover with `.test.ts` or `.test.tsx`.
- Keep comments rare and focused on non-obvious reasoning, not on what the code already says.

## Accessibility

All frontend components must:

- Use semantic HTML (`<button>`, `<dialog>`, `<nav>`, etc.) — no clickable `<div>`
- Include ARIA attributes (`aria-label`, `aria-modal`, `aria-labelledby`) on interactive elements and modals
- Support keyboard navigation (Escape closes modals, Tab moves focus)
- Trap focus inside open modals and restore it on close
- Maintain a minimum contrast ratio of 4.5:1 for text

## Issues

When writing GitHub issues:

- Describe the expected behavior and acceptance criteria
- Do not list specific files — the codebase evolves and file lists go stale fast
- Write in English
