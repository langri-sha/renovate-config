# renovate-config

The shared Renovate preset for the langri-sha repositories. It holds the rules
that treat our own packages alike everywhere, and leaves each repository's
baseline configuration and exceptions to the repository.

[`default.json`](default.json) does the following:

- Groups updates to `@langri-sha/**` packages under **langri-sha projen
  toolchain**, so they arrive as one pull request.
- For now, holds `@langri-sha/projen-project` updates from 0.57.1 or older for
  approval on the Dependency Dashboard, each on a branch of its own, until every
  repository that extends this preset and runs Renovate is past 0.57.1. Removing
  the rule before then opens every held update at once and abandons approved
  pull requests that aren't merged yet.
- Skips Renovate's release-age wait for `@langri-sha/**` packages and for
  anything matching `langri-sha/**`, such as our GitHub Actions and Terraform
  modules.
- Tracks versions pinned in a Dockerfile `ARG` that follows a
  `# renovate: datasource=… depName=…` comment, through Renovate's
  `customManagers:dockerfileVersions` preset.
- Runs lock file maintenance between 00:00 and 04:00 UTC on Saturday. It passes
  the release-age check without a release timestamp, which an update to the lock
  file doesn't have.
- Rebases pull requests only when they conflict, so a merge to the default
  branch doesn't rerun checks on every open pull request. Release tag bumps of
  `langri-sha/skills` merge themselves, so they still rebase whenever they fall
  behind. A repository that turns on automerge sets `rebaseWhen` to
  `behind-base-branch` with it, as Renovate's pull request automerge doesn't
  check that a branch is up to date.
- Holds `typescript` below 7, until typescript-eslint and jsii support it.
- Keeps the Dagger CLI and engine no newer than v1.0.0, the engine our runners
  share. A repository on a newer CLI than that engine fails its checks, so move
  the engine first, then raise it.

It does not enable automerge, and it does not extend `config:recommended`.

## Usage

Extend it next to the baseline in the repository's Renovate configuration:

```json
{
  "extends": ["config:recommended", "github>langri-sha/renovate-config"]
}
```

In a projen-managed repository `renovate.json5` is generated, so the line goes
in `.projenrc.ts` instead. `@langri-sha/projen-project` already supplies
`config:recommended`:

```ts
renovate: {
  extends: ['github>langri-sha/renovate-config'],
},
```

The reference is not pinned. Renovate loads `default.json` from this
repository's default branch, so a change reaches every repository that extends
it on its next Renovate run, subject to caching and to the repository's own
rules. Releases of this repository only tag versions; consumers don't pin them.

The preset only reaches Renovate. pnpm applies its own `minimumReleaseAge` when
installing, so a repository that uses it also lists `@langri-sha/*` in
`minimumReleaseAgeExclude` in `pnpm-workspace.yaml`.

## Contributing

Keep policy that every repository shares here, and behaviour specific to one
repository in that repository. Say which dependencies a change touches in the
pull request.

Every pull request carries a change file, from `pnpm changeset`. Changes that
release nothing, such as dependency and tooling updates, get an empty one
(`pnpm exec changeset --empty`). Dispatching the Release workflow consumes the
change files, commits the version bump to `main`, tags `vX.Y.Z` and creates the
GitHub release. Never tag by hand. The `changesets` checks of `dagger check`
fail locally without the `.merge-base` that `langri-sha/github`'s `merge-base`
action writes.

CI validates the preset with:

```sh
pnpm exec renovate-config-validator --strict default.json
```

That check, `Renovate preset`, is not a required status check yet. For a policy
change, also run a Renovate dry run against a repository that extends the
preset.
