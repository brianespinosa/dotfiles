# ~/Code: Workspace Root

Not a git repository. Each org directory has its own `CLAUDE.md` with org-specific context.

## Directories and GitHub accounts

**direnv** + **gh CLI** select the GitHub account per directory. No credentials are hardcoded.

| Directory                               | Contents                                                                      | GitHub account             | `.envrc`                                         |
| --------------------------------------- | ----------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------ |
| `@momentive_emu/`                       | SurveyMonkey internal/private repos (EMU), in `@mntv-*/` orgs                 | `bespinosa_mntv` (work)    | Own `.envrc` sets the work account               |
| `@SurveyMonkey/`                        | SurveyMonkey open source repos (standalone org, no enterprise)                | `brianespinosa` (personal) | `source_up` from root, adds non-GitHub vars only |
| `@surveymonkey-external/@sm-incubator/` | SurveyMonkey incubator repos (`surveymonkey-external` enterprise, not an EMU) | `brianespinosa` (personal) | `source_up` from root, adds non-GitHub vars only |
| `@bje/@*/`                              | `bje` enterprise orgs (not an EMU). See `@bje/CLAUDE.md`                      | `brianespinosa` (personal) | Inherits root                                    |
| `@brianespinosa/`                       | Personal user repos; long term, forks only                                    | `brianespinosa` (personal) | Inherits root                                    |
| Everything else                         |                                                                               | `brianespinosa` (personal) | Inherits root                                    |

## direnv variables

Already present in every `~/Code` subdirectory. Do not set them manually.

- `GH_CONFIG_DIR`: points `gh` at the correct stored auth session
- `GITHUB_PAT`: fetched via `gh auth token` from the active session
- `GIT_CONFIG_GLOBAL`: points `git` at the correct per-profile global config

Never prefix `gh` commands with `GH_CONFIG_DIR=...`. Run `gh <subcommand>` directly. If `gh` picks
the wrong account, verify direnv is loaded (`direnv status`) instead of overriding the variable.

| Tool  | Personal                 | Work                 |
| ----- | ------------------------ | -------------------- |
| `gh`  | `~/.config/gh/personal/` | `~/.config/gh/work/` |
| `git` | `~/.config/git/personal` | `~/.config/git/work` |

Both git profiles include `~/.config/git/base` for shared settings.

## AWS and CodeArtifact

`@momentive_emu/` installs packages through SurveyMonkey's CodeArtifact: its `.envrc` points npm
and pnpm at `~/.config/npm/work` and sets `AWS_PROFILE=eng-devplatform-ro`. Repos use it by default; keep
them on it. A repo that must use public npm instead says so in its own committed config, which
wins over the user one: `registry:` in `pnpm-workspace.yaml` for pnpm 11+, or `registry=` in
`.npmrc` for older pnpm (`mntv-pxo/feature-requests-app` does). That is the only way to change a
repo's registry.

- **pnpm** gets a fresh token on every run from `~/.local/bin/codeartifact-auth-header`
  (`tokenHelper`). Nothing to do. When `CODEARTIFACT_AUTH_TOKEN` is unset, pnpm 12 warns
  `Failed to replace env in config: ${CODEARTIFACT_AUTH_TOKEN}`; that is harmless for pnpm.
- **npm** has no helper and reads `CODEARTIFACT_AUTH_TOKEN`, which direnv set when the session
  started and which expires after about an hour. Run npm as
  `CODEARTIFACT_AUTH_TOKEN=$(codeartifact-token) npm <command>`.

Both depend on an AWS SSO session, which expires regularly. Signs: a `401` from
`*.codeartifact.*`, `TOKEN_HELPER_ERROR_STATUS`, or `codeartifact-token` reporting an expired
session. Confirm with `aws sts get-caller-identity`. If that fails, stop and ask the user to run
`! smaws` (it opens a browser to sign in), then retry. Never work around an auth failure by
switching registries (`--registry`, editing an npmrc) or deleting a lockfile.

## Cloning and new directories

- Clone into the directory matching the repo's org: `@momentive_emu/@<org>/<repo>`,
  `@bje/@<org-login>/<repo>`, `@surveymonkey-external/@<org-login>/<repo>`,
  `@SurveyMonkey/<repo>`. Credentials are inherited automatically.
- Org directories use the `@` prefix and match the GitHub org login exactly.
- Enterprise orgs nest under a directory named for the enterprise slug (`@bje/`,
  `@surveymonkey-external/`). A new org in one gets an `@<enterprise>/@<org-login>/` directory even if it has no repos yet.
- Forks stay under `@brianespinosa/`; they do not move into `@bje`.
