# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for the Sinimus repositories. Every repository carries the same `renovate.json`; what differs between repositories lives here.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Sinimus/renovate-config"]
}
```

## Presets

| Preset | Extends as | Purpose |
|---|---|---|
| `default.json` | `github>Sinimus/renovate-config` | Schedule, grouping, 7-day release age, pinned Actions, automerge by class (B, C) |
| `lockfile.json` | `github>Sinimus/renovate-config:lockfile` | Monthly lock file maintenance for pnpm and uv, opt-in per repository |
| `github-binaries.json` | `github>Sinimus/renovate-config:github-binaries` | Opt-in: binaries and npm tools pinned as `ARG` lines in a Dockerfile, see below |

## Binaries pinned in a Dockerfile (`github-binaries.json`)

Two regex managers for any `Dockerfile`. A GitHub release asset is pinned as a comment and two `ARG` lines, raised together (version and sha256 of the asset):

```dockerfile
# renovate: datasource=github-release-attachments depName=hetznercloud/cli
ARG HCLOUD_VERSION=v1.70.2
ARG HCLOUD_SHA256=<64 hex characters>
```

The version must be the release tag exactly, with its `v` where the project uses one: Renovate looks the digest up under `releases/tags/<version>` and silently skips the update when that tag does not exist. An npm tool installed in the image is pinned the same way with `datasource=npm` and only the `_VERSION` line. Both datasources carry release timestamps, so the 7-day rule of `default.json` applies. The preset comes from the konzole repository (PR #73, 30 October 2026), where `--dry-run=extract` found all 12 pinned binaries.

## What `default.json` does

| Setting | Value | Note |
|---|---|---|
| Schedule | Monday 05:00 to 20:59, `Europe/Prague` | Cron `* 5-20 * * 1` (owner's ruling r668, 2 November 2026: a window of 05:00 to 08:59 saw no Renovate run after the checks turned green); `updateNotScheduled: false` keeps existing PRs still outside the window |
| Rebase | `rebaseWhen: "conflicted"` | An open PR is rebuilt only when it conflicts with the base branch, not after every merge into it. The default `auto` rebuilds every automerge PR, and every PR in a repository whose branch protection requires up-to-date branches, after each merge into the base, and each rebuild reruns the whole CI (owner's yes of 2 November 2026 after the Actions minutes review: 455 of 3,000 minutes in two days). In a repository that requires up-to-date branches (up-kompas) a PR behind the base waits for "Update branch" or the rebase checkbox before it can merge |
| Grouping | One PR "weekly updates" per repository for minor, patch, digest and pin updates | Major updates stay one PR per dependency; monorepo groups from `config:recommended` still apply |
| Release age | `minimumReleaseAge: "7 days"`, `internalChecksFilter: "strict"` | No branch or PR exists until the version is 7 days old |
| Security fixes | `vulnerabilityAlerts` with `minimumReleaseAge: "2 days"`, `automerge: true` with `automergeType: "pr"` and `platformAutomerge: false`, group `security updates` and `separateMajorMinor: false` | Raised on any day (they skip schedule and limits), all in one PR per repository (`renovate/security`, majors included), for versions at least 2 days old; merged by Renovate itself once every check run on the branch is green, in every repository (owner's rulings r616, r666 and RS261122-8, 22 November 2026, which ended "never automerged"). A repository without checks never merges one |
| OSV | `osvVulnerabilityAlerts: true` | Vulnerability PRs from the OSV database for direct dependencies (npm, PyPI, Go and others), in place of GitHub Dependabot alerts; OSV also makes Renovate skip updates flagged as malicious |
| GitHub Actions | `helpers:pinGitHubActionDigests`, own group `github-actions`, majors in `github-actions major` | `uses: owner/action@<sha> # v4`; non-major Action updates come in a separate weekly PR, so a PR either touches `.github/` or does not; every major update the github-actions manager finds (Actions, runner images such as `ubuntu-26.04`, runtime versions in `with:`) comes in one PR per repository |
| Docker | `dockerfile` and `docker-compose` managers of `config:recommended` | Base images in a Dockerfile follow their tag: only the digest moves (minor and major updates are off) and there is no wait for a release date, see below. The last `FROM` is pinned to its digest when its tag is versioned (`node:24-alpine`, not `nginx:stable-alpine`). Other Docker images (Compose, service containers) are updated as before. GHCR has no release timestamps, so digest updates of `ghcr.io/sinimus/**` (own CI images) skip the 7-day rule; other third-party GHCR images keep it |
| Automerge | Only classes B and C below, and security fixes | Top-level `automerge: false`; three package rules and `vulnerabilityAlerts` turn it on, the rules each for a fixed list of repositories (owner's rulings r617, 31 October 2026, and RS261122-8, 22 November 2026) |
| Private GHCR images | `hostRules` for `ghcr.io` (`hostType: docker`) | The token is `{{ secrets.GHCR_READ_TOKEN }}`, a secret of the Mend Renovate app (Credentials of the organization at developer.mend.io), never a value in this public repository. Without it Renovate cannot read the digests of `ghcr.io/sinimus/*` ("No docker auth found" in the Dependency Dashboard). Renovate applies `secrets` after it has resolved the presets a repository extends (`lib/workers/repository/init/merge.ts`), so a reference in a preset works as in `renovate.json` |
| Concurrency | `prConcurrentLimit: 5` | Bounds CI minutes on a first run |

## Automerge classes (ruling r617)

An update merges itself only when it passes **A** and then **B** or **C**. Everything else, and every update in a repository on neither list, is merged by hand.

**A, always.** A `minor`, `patch`, `pin`, `digest` or `pinDigest` update, never `major`; a security update follows `vulnerabilityAlerts` instead (Renovate applies it as the last rule: 2 days, automerge in every repository, majors included); 7 days old (`minimumReleaseAge`, `internalChecksFilter: "strict"`); and every check run on the branch green. `platformAutomerge: false` makes Renovate merge the PR itself after reading all check runs; GitHub's own auto-merge would wait only for the checks a ruleset marks as required. A repository without any workflow on `pull_request` never gets a green branch (Renovate reports "yellow" when there are no check runs) and so never automerges.

**B, tooling in repositories that do not deploy on merge**: `konzole`, `unraid-scripts`, `rag-service`, `nanoclaw`, `kuzu-mcp-server`.

- npm `devDependencies` and uv `dependency-groups` / `tool.uv.dev-dependencies` whose name is on the list: `eslint`, `@eslint/**`, `eslint-*`, `typescript-eslint`, `@typescript-eslint/**`, `prettier`, `prettier-plugin-*`, `@types/**`, `vitest`, `@vitest/**`, `jest`, `@jest/**`, `jest-*`, `@testing-library/**`, `@playwright/test`, `husky`, `lint-staged`, `knip`, `ruff`, `mypy`, `pytest`, `pytest-*`, `types-*`. They come in their own weekly PR, `weekly tooling`. The boundary is the name, not the dependency type: `vite`, `tailwindcss` or `typescript` are dev dependencies that change what is built, so they are not on the list.
- GitHub Actions (`uses: owner/action`, depType `action`) in the `github-actions` PR. Runtime versions passed in `with:`, service and container images and runner images are found by the same manager but are not Actions; they come in `github-actions versions` and are merged by hand (in `rag-service` the Qdrant image of the integration job mirrors production on purpose).
- Actions in workflows that deploy, publish or write to the repository (`deploy*`, `release*`, `*publish*`, `docker-build`, `ci-cd`, `pipeline`, `bump-version`, `update-tokens`, `label-pr`) come in `github-actions deploy` and are merged by hand. None of the five repositories deploys today; the list keeps that true if one starts to.

**C, the whole weekly group in repositories with browser tests**: `jotl-companion`, `hegemony-companion-app`, `gwt-new_zealand-companion`, `root-companion`, `stationfall-companion-app`, `hanka-website`, `sinimus-portfolio`; since RS261122-8 also the repositories whose image the server deploys through its own gated pull request (the digest goes into `images.env` of `Sinimus/server`, nothing deploys from the repository itself): `qdrant-dedup`, `kb-consolidate`, `bm25-embed`, `media`, `qdrant-ingest`, `docs-runtime`, `rp`, `fragnerka-assist`. For these the gate is the pull request checks (tests, linters, Trivy, image build without push) and the server's own review of the digest, not browser tests. The browser tests describe the first seven. Their pull requests build the production image from the Dockerfile that ships, start it and run a Playwright suite in headless Chromium that opens every page (the jotl, hegemony, gwt, root and stationfall suites read `e2e/routes.json`; hanka-website and sinimus-portfolio walk their pages in `e2e/smoke.spec.ts`) and fail on `pageerror` or `console.error`. In `hanka-website` the suite also sends an empty `POST /api/contact` and expects 400; the CI container there has placeholder Brevo values and `api.brevo.com` resolves to the loopback, so no mail can leave. The deploy job needs the browser checks in every class C repository except `hanka-website`, which Coolify deploys by webhook on every push to `main`; there the gate is the pull request itself, since Renovate merges only when every check run is green. GitHub Actions are excluded in class C, because the workflows of these repositories build, gate or trigger the deploy.

Renovate merges only inside the schedule window (Monday 05:00 to 20:59). With `updateNotScheduled: false` the branch worker stops at the schedule check before it reaches the merge step (`lib/workers/repository/update/branch/index.ts`), so a PR whose checks turn green after the last run of the window waits for the next Monday.

Renovate merges a group only when every update in it may automerge (`lib/workers/repository/updates/generate.ts`, `config.automerge = upgrades.every(...)`), which is why class B needs its own groups.

**Adding a repository or a tool** takes one line in `default.json` and one in `scripts/check.sh`, in one PR. `check.sh` holds the same lists and fails when they differ.

### Base images in a Dockerfile: digest only, no age check

For the `dockerfile` manager two rules apply. Minor and major updates are off, so `FROM python:3.12-slim` stays on 3.12 and only its digest is refreshed; moving to another Python, Node or tool version is a deliberate edit of the Dockerfile. Patch updates stay on, which is what an exact tag such as `0.12.23` needs, because the digest of an exact tag never changes. And `minimumReleaseAge` is `null`: a release time for a base image is not reliably available. GHCR sends none, and the Docker Hub API refuses anonymous paging past the first 1000 tags of a repository, so Renovate falls back to a tag list without times. Under the default `minimumReleaseAgeBehaviour: "timestamp-required"` every such release is then pending, and one pending base image holds the whole `weekly updates` branch of the repository (seen in a Dependency Dashboard under "Pending Status Checks"). Without the first rule the same group would also carry `python:3.12-slim` to `3.15-slim` as a minor update and drop the plain digest bump as an "upgrade collision". The 7-day rule is unchanged for libraries (npm, PyPI, GitHub tags and Actions).

### Digest of the last `FROM`

The final stage of a Dockerfile is pinned to its digest when the tag starts with a digit (`matchCurrentValue: "/^\\d/"`). Pinning makes the base image move only through a PR that waited 7 days; an unpinned base is whatever the registry serves at build time, with no age check at all. Docker Hub gives each tag a release time (`tag_last_pushed`), and Renovate ages a digest update by the time of the newest version the tag matches. An unversioned tag such as `nginx:stable-alpine` matches no version, so it has no timestamp: under the default `minimumReleaseAgeBehaviour: "timestamp-required"` its digest updates would wait forever, and the pin would freeze the base. Those tags stay unpinned until the repository moves to a versioned tag (`nginx:<major>.<minor>-alpine` instead of `nginx:stable-alpine`). Source: `lib/workers/repository/process/lookup/index.ts` and `lookup/digest.ts` (`applyMinimumReleaseAgeToDigestUpdate`), Renovate 44.198.

## Behaviour that is not obvious

- **Security updates skip `minimumReleaseAge` by default.** Renovate's `vulnerabilityAlerts` object ships with `minimumReleaseAge: null`; this config sets it to 2 days. Renovate applies `vulnerabilityAlerts` as the last package rule of each alert, so its `automerge: false` wins over classes B and C. Each alert becomes a package rule appended after ours with the whole object under `force`, and `mergeChildConfig` spreads `force` over the result of every later merge (`lib/workers/repository/init/vulnerability.ts`, `process/vulnerabilities.ts`, `lib/config/utils.ts`). Renovate's default sets `groupName: null` there, which keeps a fix out of `weekly updates`; this config sets the group `security updates` instead, so every fix of a repository lands in one branch `renovate/security` and one CI run, and a new alert is added to the open PR (owner's ruling r666, 2 November 2026). `separateMajorMinor: false` keeps a major fix (vitest v4 in up-kompas #19, 2 November 2026) in the same PR: with the default `true` the branch name gets a `major-` prefix (`lib/workers/repository/updates/branch-name.ts`).
  It changes nothing else for a fix, because the `lowest` fix strategy leaves one candidate version before the major/minor buckets are formed (`process/lookup/vulnerability.ts`). The other side of one PR: a fix whose lock file cannot be updated (a uv package younger than `exclude-newer`, see below) leaves the shared PR failing for every fix in it. Renovate also needs the Dependency graph and Dependabot alerts enabled on the repository, and `read` access to Dependabot alerts for the app, otherwise no security PR is raised. An urgent fix can be forced from the Dependency Dashboard.
- **Renovate does not pass its release age to pnpm or uv.** For npm it adds `--before`, for pnpm and uv it does nothing, and lock file maintenance is not enforced at all. The age holds for direct dependencies Renovate itself bumps. Transitive versions are chosen by pnpm or uv when they rewrite the lock file, so the repository needs its own guard: `minimumReleaseAge` in `pnpm-workspace.yaml`, `exclude-newer = "7 days"` under `[tool.uv]` in `pyproject.toml`. That is why `lockfile.json` is a separate preset and not part of `default.json`.
- **The 2-day fast path and the repositories' own 7-day guards.** Docker tags, GitHub Actions and the `github-binaries` pins have no guard of their own, so 2 days apply directly. In a pnpm repository Renovate writes the exception itself: a security PR adds `<package>@<version>` under `minimumReleaseAgeExclude` in `pnpm-workspace.yaml` with the comment `Renovate security update` (`lib/modules/manager/npm/artifacts.ts`, `updatePnpmWorkspace`; seen in upol_knowledge_hub #78, 30 October 2026). Read that line in review; the entry stays after the merge until it is removed by hand once the version is 7 days old. uv has no such step: `exclude-newer` refuses a version younger than 7 days and the security PR fails to update `uv.lock`. A uv fix that cannot wait goes in by hand: a PR with a per-package `exclude-newer-package`, after reading the diff and provenance of the new version, merged by the owner and never automerged, the exception removed at day 7.
- **`requires-python` is never raised.** The pep621 manager reads `requires-python` as a dependency and offered `>=3.12,<3.13` to `>=3.15,<3.16` as a minor update inside `weekly updates` (homegym #10, 2 November 2026); CI, Dockerfiles, `.python-version` and `uv.lock` stayed on 3.12 and `uv sync --frozen` failed. The Python runtime moves in its own PR that changes all of them together.
- **`.python-version` is never raised either.** The pyenv manager reads the file as a dependency and raised `3.12` to `3.15` inside `weekly updates` (kuzu-mcp-server #22, 2 December 2026); `requires-python` allows only `<3.14` there, so Renovate could not update `uv.lock`. The manager is off, and the runtime moves in the same deliberate PR as above.
- **pnpm 11 and later no longer read `onlyBuiltDependencies` or `ignoredBuiltDependencies`.** This is advice for the consuming repositories; no preset can set it. A dependency with a build script that `allowBuilds` does not list makes the install fail with `ERR_PNPM_IGNORED_BUILDS`, so a repository has to carry the map before it takes pnpm 12. `allowBuilds` exists since pnpm 10.26, so it can go in ahead of that update. For `esbuild`, whose platform binary arrives as an optional dependency and whose script only verifies it, `pnpm-workspace.yaml` gets:

  ```yaml
  allowBuilds:
    esbuild: false
  ```
- **Update types without a release timestamp** (`lockFileMaintenance`, `lockfileUpdate`, `replacement`, `pin`, `bump`, `rollback`) have the age check switched off, as in Renovate's own `security:minimumReleaseAge*` presets. Left on, they would wait forever. `pinDigest` is switched off too, for all managers (Actions and Docker pins alike): pinning to the digest the tag already resolves to is safer than leaving it floating.
- **Registries without release timestamps** (GHCR, Quay, ECR) hold digest updates indefinitely under the default `minimumReleaseAgeBehaviour: "timestamp-required"`. Docker Hub, npm, PyPI and GitHub tags have timestamps. For our own CI images (`ghcr.io/sinimus/**`) `default.json` waives the age for digest updates; a third-party GHCR image outside a Dockerfile keeps the rule, so its digest updates wait until the registry gives timestamps or a package rule waives the age (`minimumReleaseAgeBehaviour: "timestamp-optional"`). Base images in a Dockerfile are exempt from the age check altogether (see above).

## Checks

`scripts/check.sh` runs `renovate-config-validator --strict` on the three presets (through `pnpm dlx`, Node 24) and asserts the invariants above with `jq`: 7 days for updates and 2 days with automerge as a PR after all checks for security fixes, the `ghcr.io` host rule holding only a `{{ secrets.NAME }}` reference, strict filter, `automerge: true` exactly four times (the three class rules and `vulnerabilityAlerts`; three in `packageRules`), each class rule scoped to exactly its list of repositories, non-major only and merged by Renovate after all checks, the tooling group holding exactly the name list, the rules for deploying workflows and non-Action dependencies coming after the Actions rule, digest pins only for versioned final stages, and lock file maintenance never automerged. `scripts/test-check.sh` breaks one invariant at a time in a copy of the presets and expects `check.sh` to fail on each.

Run both by hand before every PR; nothing runs them in CI. `check.sh` needs `jq`, `fnm` with Node 24.22.2 (`fnm exec --using 24.22.2`), `pnpm` and the network (about a minute); `SKIP_VALIDATOR=1` skips the validator step and `CONFIG_DIR` points it at another copy of the presets. Besides the invariants above it asserts that OSV alerts are on, that the GHCR waiver is exactly one rule for `ghcr.io/sinimus/**` digests, that the Dockerfile age waiver is exactly one rule for the `dockerfile` manager and that major and minor updates are off there, the shape of the security group and the Actions and major groups, and that exactly one rule sets `pinDigests`.

## Deployment

There is no deploy step. Consuming repositories reference `github>Sinimus/renovate-config` (plus `:lockfile` and `:github-binaries`), so a change takes effect once it is merged to `main` and the Renovate GitHub App next reads it on its schedule.

Planned: a rule that pins GHCR images to their digest for a private infrastructure repository. It is not in the presets yet. `scripts/check.sh` today allows exactly one `pinDigests` rule (Dockerfile final stage) and one age waiver per scope above, so such a rule changes `check.sh`, `test-check.sh` and this section in the same PR.

The rules were tried with `renovate --platform=local` (dry-run `lookup`, Renovate 44.181.0) on clones of `jotl-companion` and `root-companion` (class C) and `nanoclaw` and `rag-service` (class B) on 31 October 2026, with the branch config inlined as `renovate.json`. The local platform calls every repository `local`, so the clone's own name in the class list was replaced by `local` for the run. Results, from the branch configs Renovate generated: in class C the `weekly updates` group automerges, while Actions, majors and the pnpm security update (`renovate/npm-pnpm-vulnerability`) do not; in class B `weekly tooling` (eslint, prettier, typescript-eslint, `@types/node`) and the Actions PR automerge, while `weekly updates`, `github-actions versions`, `github-actions deploy`, majors, lock file maintenance and the vitest security update do not. The local platform does not create branches, so the merge itself shows only on a real run.

## Sources

Renovate documentation, checked 30 October 2026 against the `main` branch of `renovatebot/renovate`: `docs/usage/configuration-options.md` (`minimumReleaseAge`, `vulnerabilityAlerts`, `schedule`, `automerge`, `lockFileMaintenance`), `docs/usage/key-concepts/minimum-release-age.md`, `docs/usage/config-presets.md`, `lib/config/presets/internal/security.preset.ts`, `lib/config/options/index.ts` (defaults of `vulnerabilityAlerts`).
