# AGENTS.md: Raditail (library monorepo)

<!-- agent-protocol:start -->

> **Agent protocol (Apps for All).** Before any change, read in order: `../../../../../AGENTS.md` (portfolio rules and session protocol), `../../../../AGENTS.md` and `../../../../STATUS.md` (lifecycle row: **raditail**), this file, then `STATUS.md` in this folder (working state). Before you finish: run the checks in this file, add a session log entry to `STATUS.md`, and update the workspace `STATUS.md` row if a version, track, deploy or publish fact changed.

<!-- agent-protocol:end -->

This is the single source of agent instructions for every tool. `CLAUDE.md` and `GEMINI.md` only point here. Edit this file, never those.

## 1. What this is

Raditail is an accessible React component library built on Radix UI primitives and Tailwind CSS. npm `raditail` (MIT). Storybook live at https://raditail.arifcodes.com. Companion starter app lives next door in `../raditail-starter`. Stage: Live (0.3.0). pnpm workspace with `packages/raditail` (the library) and `packages/docs` (Next.js docs site).

## 2. Source of truth docs

- `CONTRIBUTING.md`: setup, workflow, changesets and coding guidelines. Follow it.
- `packages/raditail/README.md`: package usage guide.
- `PUBLISHING.local.md`: Arif's local publishing notes. Gitignored, never commit it or copy its contents elsewhere.

## 3. Commands

```
pnpm install
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

Component playground and docs:

```
pnpm storybook
pnpm docs:dev
```

## 4. Architecture map

- `packages/raditail/src/components/`: components. `src/stories/`: Storybook stories. `src/__tests__/`: tests.
- `packages/raditail/src/theme/`: Tailwind preset and theme CSS. `src/index.ts`: public exports.
- `packages/raditail/scripts/`: build helpers (`add-use-client.mjs`, `copy-theme-css.mjs`).
- `packages/docs/`: Next.js docs site.
- `.changeset/`: pending release notes.

## 5. Non negotiable rules

- Accessibility first: keep Radix behavior (focus, keyboard, ARIA). Never replace a Radix primitive with a div.
- Every new or changed component needs a story and a test, and must be exported from `src/index.ts`.
- A breaking change to an export or a theme token needs a major or minor changeset and a note for `../raditail-starter`.

## 6. Conventions

- Follow the Coding Guidelines in `CONTRIBUTING.md`. ESLint, Prettier, Husky hooks.
- Use a changeset (`pnpm changeset`) for every user visible change.

## 7. Release, deploy and store sync

- Releases run from `.github/workflows/release.yml` on `main` with changesets and npm trusted publishing. Ask Arif before merging a release or pushing to `main`.
- Storybook is hosted on Render behind Cloudflare at `raditail.arifcodes.com`. Ask before changing hosting.
- After a publish, update the `raditail` rows in `Web & Others/STATUS.md` and tell Arif whether `raditail-starter` should upgrade.

## 8. Known gaps and hazards

- `storybook-static/`, `.vercel/` and `.next/` are build or local output and are gitignored.

## 9. Definition of done

- `pnpm typecheck`, `pnpm lint`, `pnpm test` and `pnpm build` pass.
- Story, test and changeset added for component changes.
- `STATUS.md` has a session log entry.
