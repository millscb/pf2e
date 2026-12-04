# Local PF2e development for Foundry VTT v14

This branch is an experimental development branch based on `v13-dev`. **The base system is PF2e 7.12.2 and declares Foundry 13 compatibility, not Foundry 14.** Do not install this branch on a production Foundry v14 server until the v14 compatibility work is completed and tested.

## Goals

- Develop custom PF2e game-system features without altering the upstream tracking branch.
- Preserve compatibility with existing worlds and compendium data whenever possible.
- Keep development, testing, and production deployment separate.
- Maintain a small, reviewable change set with tests for each custom feature.

## Build and test

Use Node.js 24 and the repository's existing package-lock.json:

```bash
npm ci
npm run build
npm test
```

`npm test` runs the lint pretest and Jest tests. The repository's GitHub Actions CI currently targets `v13-dev`; custom-branch checks need to be configured separately. Build behavior and prerequisites should be validated on the development host before automated deployment.

## Local checkout

```bash
git clone https://github.com/millscb/pf2e.git
cd pf2e
git checkout local/foundry-v14
npm ci
```

## Deploy only after compatibility verification

The existing `build/link-foundry.ts` script can remove an existing `systems/pf2e` folder when linking development output. **Do not run `npm run link` against the production Foundry data directory.** Use a separate test Foundry user-data directory and test worlds. Never overwrite a live `systems/pf2e` directory without a verified backup and rollback plan.

Current server layout (recorded for deployment planning, not automatic access):

- Application: `/home/millscb/v14/app`
- User data: `/home/millscb/v14/data`
- Backups: `/home/millscb/v14/backups`
- Process manager: PM2 (`foundry`)

The existing upstream system manifest identifies `id: pf2e`, `version: 7.12.2`, and `compatibility.maximum: 13`. It also points to upstream release and manifest URLs. Before publishing custom builds, evaluate update metadata, a distinct distribution version, upgrade/migration behavior, and server compatibility. **Do not simply change the maximum compatibility field to 14 and assume compatibility.**

## First milestones

1. Establish branch build and test baseline, including CI on `local/foundry-v14`.
2. Audit changes required by Foundry v14 and identify a suitable v14-compatible upstream baseline if one is available.
3. Create an isolated test installation; test world loading, character sheets, compendium packs, combat, rules elements, migration, and common module interactions.
4. Implement custom features incrementally with targeted regression tests.
5. Document a versioned artifact, predeployment backup, rollback procedure, and validated deployment onto the server.

## Feature design guidance

Use a standalone Foundry module for optional UI and hooks that can be implemented with stable public APIs. Modify this system fork for fundamental PF2e rule engines, actor/item models, sheets, or other core behavior that cannot be implemented cleanly through a module. Keep local changes clearly separated so upstream merges remain practical.
