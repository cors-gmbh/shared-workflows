# CORS Shared GitHub Workflows

Reusable GitHub Actions workflows for CORS Pimcore projects and bundles.

**Replaces:** `.project-gitlab-ci.yml`, `.bundle-gitlab-ci.yml`

## Workflows

| Workflow | Replaces (GitLab) | Description |
|---|---|---|
| `project-ci.yaml` | `.project-gitlab-ci.yml` include | Test → Build → Manifest für Pimcore-Projekte in einem Aufruf. Der Caller `ci.yaml` ist in allen Projekt-Repos identisch (File-Sync); Registry-Pfad und Manifest-Repo werden aus dem Repo-Namen abgeleitet, Overrides per Repo-Variablen `GCP_REGISTRY_PATH`, `CD_REPO`, `NGINX_VERSION` |
| `php-test.yaml` | `test` stage (project + bundle) | ECS, PHPStan, Psalm, Twig/YAML/Container lint, Helm lint, PHPUnit (unit and functional, see [PHPUnit](#phpunit)), Infection (see [Mutation testing](#mutation-testing)) |
| `behat.yaml` | — | Behat suites of a bundle on CoreShop's testing kit (mirror of coreshop/workflow-collection's `behat.yml`, see [Behat](#behat)) |
| `containerize.yaml` | `build_and_push` stage | Multi-target Docker build, GHCR or GCP registry; targets missing from the Dockerfile are skipped (pimcore-docker 9.x and 10.x projects) |
| `update-manifest.yaml` | `update_manifest` stage | CD repo update via yq or helm template (GitOps) |
| `secobserve-scan.yaml` | — | Trivy scan of the built images or of the lock files, imported into SecObserve (see [SecObserve scan](#secobserve-scan)) |
| `frontend-build.yaml` | — | Build Pimcore Studio frontend (Rsbuild), type-check, commit assets |
| `pr-guardrail.yml` | — | PR guardrails: branch/issue conventions, description, CI state ([docs](docs/GUARDRAILS.md)) |
| `pr-to-project.yml` | — | Add PRs to the Projects-V2 boards of their linked issues |
| `sync-files.yml` | — | Lebt in [`shared-workflows-private`](https://github.com/cors-gmbh/shared-workflows-private): verteilt Guardrail-Caller, PR-Template, CI-Caller (`ci.yaml`) und Dependency-Update-Caller in die Org-Repos (Konfiguration und Templates dort — die Repo-Liste bleibt privat) |

## Quick Start

### Project repo (`.github/workflows/ci.yaml`)

```yaml
name: CI/CD

on:
  push:
    branches: [staging, master]
  pull_request:
    branches: [staging, master]

jobs:
  test:
    uses: cors-gmbh/shared-workflows/.github/workflows/php-test.yaml@main
    with:
      php-version: "8.3"
      phpstan: true
    secrets:
      composer_auth: ${{ secrets.COMPOSER_AUTH }}

  build:
    needs: test
    if: github.event_name == 'push'
    uses: cors-gmbh/shared-workflows/.github/workflows/containerize.yaml@main
    with:
      container-tag: ${{ github.ref_name }}-${{ github.sha }}
      app-env: ${{ github.ref_name == 'master' && 'prod' || 'staging' }}
      push-latest: true
      branch-name: ${{ github.ref_name }}
    secrets:
      composer_auth: ${{ secrets.COMPOSER_AUTH }}

  manifest:
    needs: build
    uses: cors-gmbh/shared-workflows/.github/workflows/update-manifest.yaml@main
    with:
      container-tag: ${{ github.ref_name }}-${{ github.sha }}
      cd-repo: my-project-manifest
      cd-repo-branch: ${{ github.ref_name }}
    secrets:
      cd_push_token: ${{ secrets.CD_PUSH_TOKEN }}
```

### Bundle repo (`.github/workflows/ci.yaml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    uses: cors-gmbh/shared-workflows/.github/workflows/php-test.yaml@main
    with:
      php-version: "8.4"
      pimcore: false
      psalm: true
    secrets:
      composer_auth: ${{ secrets.COMPOSER_AUTH }}
```

### PHPUnit

`php-test.yaml` runs PHPUnit in two optional jobs. Both detect by themselves whether the repo has
tests, so they can be enabled for repos without tests:

- `phpunit: true` runs PHPUnit without database. Skipped when there is no `phpunit.xml(.dist)` or
  no `*Test.php` below `tests/` outside the functional path. Default arguments:
  `--exclude-testsuite functional`, override with `phpunit-args`.
- `phpunit-functional: true` installs Pimcore against MySQL and OpenSearch service containers
  (`vendor/bin/pimcore-install $pimcore-install-args`) and runs `phpunit-functional-args`
  (default `--testsuite functional`) with `PIMCORE_FUNCTIONAL=1`. Skipped when
  `phpunit-functional-path` (default `tests/Functional`) contains no `*Test.php`; an empty
  directory with `.gitkeep` does not count. The kernel boots with `APP_ENV=dev` and the
  registration from `env_local`, database and OpenSearch come from environment variables
  (`DATABASE_URL`, `PIMCORE_OPENSEARCH_DSN`). `functional-opensearch-image: ''` skips OpenSearch.

```yaml
    with:
      phpunit: true
      phpunit-functional: true
      pimcore-install-args: '--install-profile=App\InstallProfile\StudioInstallProfile'
```

Functional tests should skip themselves without `PIMCORE_FUNCTIONAL=1`, so a plain local
`vendor/bin/phpunit` stays fast.

`project-ci.yaml` forwards all PHPUnit inputs (`phpunit`, `phpunit-args`, `phpunit-functional`,
`phpunit-functional-path`, `phpunit-functional-args`, `pimcore-install-args`) to `php-test.yaml`.

### Mutation testing

`infection: true` runs [Infection](https://infection.github.io) on the unit tests in its own job
(PHP with `pcov`). Skipped when the unit PHPUnit job would be skipped or the repo has no
`infection.json5`, `infection.json5.dist`, `infection.json` or `infection.json.dist`, so it can be
enabled for every repo. Test suite, source directories and the thresholds (`minMsi`,
`minCoveredMsi`) belong in the repo's Infection config — the job fails when the config's
thresholds are missed. Surviving mutants are annotated on the PR (`--logger-github`).
`infection-args` adds arguments, e.g. only mutating the lines a PR changed (`base_ref` is empty on
push, so the expression falls back to the whole code base there):

```yaml
    with:
      phpunit: true
      infection: true
      infection-args: ${{ github.event_name == 'pull_request' && format('--git-diff-lines --git-diff-base=origin/{0}', github.base_ref) || '' }}
```

The checkout has the full history, so `--git-diff-*` finds its base. Both inputs are also
forwarded by `project-ci.yaml`.

### Behat

`behat.yaml` runs the Behat suites of a bundle on CoreShop's testing kit: MySQL and OpenSearch as
service containers, Pimcore installed with the kit's install profile, `coreshop:install`, the bundle's
installer, then `behat --strict -p <profile>`. It is a mirror of
`coreshop/workflow-collection/.github/workflows/behat.yml@v1`: that workflow reads the coreshop org
secrets through `secrets: inherit`, which GitHub only passes to called workflows of the same
organization, so cors-gmbh repos reach it with every secret empty. The mirror takes the secrets
explicitly and has one input of its own, `apt-packages` (packages the runner image lacks, e.g. `xsltproc`); inputs
and steps are otherwise the same, so changes of the original can be taken over 1:1.

```yaml
jobs:
  behat:
    uses: cors-gmbh/shared-workflows/.github/workflows/behat.yaml@main
    with:
      php_versions: '["8.4", "8.5"]'
      pimcore_versions: '["^2026.2"]'
      install-data-hub: false
      run-symfony-server: false          # true for the Studio and storefront profiles
      behat-profile: "default"           # or ui_studio / ui
      run-bundle-installer: "MyBundle"
    secrets:
      composer_auth: ${{ secrets.COMPOSER_AUTH }}
      # Written to .env.local and .env.test.local; lines with an empty value are dropped, so an unset
      # secret falls back to the committed .env (e.g. the instance identifier).
      env_local: |
        PIMCORE_ENCRYPTION_SECRET=${{ secrets.PIMCORE_ENCRYPTION_SECRET }}
        PIMCORE_INSTANCE_IDENTIFIER=${{ secrets.PIMCORE_INSTANCE_IDENTIFIER }}
        PIMCORE_PRODUCT_KEY=${{ secrets.PIMCORE_PRODUCT_KEY }}
```

### SecObserve scan

`secobserve-scan.yaml` scans a project with Trivy and imports the result into SecObserve,
independent of the [trivy-secobserve-operator](https://github.com/cors-gmbh/trivy-secobserve-operator):
for projects that do not run in one of our clusters, or whose CI or infrastructure is elsewhere.
Scan and import are SecObserve's own actions
([secobserve_actions_templates](https://github.com/SecObserve/secobserve_actions_templates),
pinned to a commit).

- `mode: image` scans the images that `containerize.yaml` pushed, in the registry: OS packages,
  the PHP runtime (from the image SBOM) and the composer/npm packages in the image. Which images
  is derived from the Dockerfile like `containerize.yaml` does: `cors_php` → `php-alpine`
  (pimcore-docker >= 10) or `php-alpine-fpm`, `cors_nginx` → `nginx`. The blackfire, supervisord
  and cli variants of 9.x are left out (same packages as fpm); `images` overrides the list.
- `mode: app` scans the lock files of the repository (`composer.lock`, `package-lock.json`,
  `yarn.lock`), for projects without an image of ours. The PHP runtime and the OS packages of the
  server are not part of it.

Every service (image name, or `app`) gets its own vulnerability check with the stable file name
`ci_<service>.cdx.json`, so SecObserve resolves findings that disappear between two imports.
Licenses are imported, too (`so_suppress_licenses: false`).

`project-ci.yaml` runs it after the build with `secobserve-scan: image|app`; in the synced
`ci.yaml` that is the repository variable `SECOBSERVE_SCAN`. The job does not block the
manifest update. A scan right after the build only knows the CVEs of that day, so the synced
caller `secobserve-scan.yml` (from `shared-workflows-private`) scans again every night.

| Variable / secret | Where | |
|---|---|---|
| `SECOBSERVE_API_BASE_URL` | variable (org) | backend URL without `/api` |
| `SECOBSERVE_API_TOKEN` | secret (org) | user with the `Upload` role in the products |
| `SECOBSERVE_SCAN` | variable (repo) | `image` or `app`; not set = no scan |
| `SECOBSERVE_PRODUCT` | variable (repo) | product name, default: repository name |
| `SECOBSERVE_PRODUCT_GROUP` | variable (org/repo) | product group for new products, default: none |
| `SECOBSERVE_REFS` | variable (repo) | nightly scan: JSON list of branches, default `[PROD_BRANCH, STAGE_BRANCH]` |

A missing product is created before the import (the import itself does not create products),
in the product group `SECOBSERVE_PRODUCT_GROUP` if set; the API user then needs permission to
create products (`create-product: false` turns it off). The branch is the git branch
(`master`, `staging`) and is created on the first import. A project that the operator
already covers should not be scanned here as well: both would report the same findings in the
same product.

### Studio frontend build (`.github/workflows/frontend-build.yaml`)

For bundles that ship a compiled Pimcore Studio frontend. Type-checks and builds
the frontend, and commits the produced public assets back to the release branch.

Call it twice: pull requests verify only (`commit: false`), so their diffs stay
limited to the actual source changes, and the assets are committed once per push
to the release branch (`commit: true`, the default).

The Studio bundle repos do not write this caller themselves: the file sync in
`shared-workflows-private` distributes one `frontend-build.yaml` to every repo of
the Studio bundle group. That caller fits every layout because the workflow
resolves the npm project directory itself (`working-directory`: repository root
or `assets/`) and stages the build archives with the default pathspec
`*build-dist/*`. A repo only has to provide `npm run build` that produces
`Resources/build-dist/build-<id>.zip` (see below).

```yaml
name: Studio Frontend Build

on:
  pull_request:
    branches: [main]
  # `paths-ignore` keeps the asset commit from triggering another (no-op) build
  push:
    branches: [main]
    paths-ignore:
      - 'src/Resources/public/studio/build/**'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  # Gating on `push` rather than on "not a pull request" keeps a manual run on a
  # feature branch from committing assets to that branch.
  verify:
    if: ${{ github.event_name != 'push' }}
    permissions:
      contents: read
    uses: cors-gmbh/shared-workflows/.github/workflows/frontend-build.yaml@main
    with:
      commit: false
      file-pattern: 'src/Resources/public/studio/build/*'

  build:
    if: ${{ github.event_name == 'push' }}
    permissions:
      contents: write
    uses: cors-gmbh/shared-workflows/.github/workflows/frontend-build.yaml@main
    with:
      commit: true
      file-pattern: 'src/Resources/public/studio/build/*'
    secrets:
      gh_app_id: ${{ secrets.GH_APP_ID }}
      gh_app_private_key: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

Two things the consuming repo has to get right:

- **Build id from the sources.** The build has to derive its output directory
  from a hash of the sources, not from a random uuid — otherwise every run
  rewrites every asset path and commits a diff that contains no real change.
- **Prefer the build archive model.** Since `@pimcore/studio-ui-bundle` 2026.2
  (and 2025.4.12) Pimcore ships `studio-package-build`, which packages a build
  directory carrying a `.build-id` file into `Resources/build-dist/build-<id>.zip`
  and keeps the archive of an unchanged id untouched. The expanded build under
  `Resources/public/studio` stays gitignored and is extracted at cache warmup
  by Pimcore's `BuildArchiveExtractor`: the bundle's `WebpackEntryPointProvider`
  implements `BuildArchiveProviderInterface` through `BuildArchiveExtractionTrait`
  and points at the archive glob and the target directory. With that model the
  repository tracks one small zip per bundle instead of hundreds of asset files,
  and this workflow commits only when a build id actually changed. Call it with
  `file-pattern: 'src/Resources/build-dist/*'` (a git pathspec — `*` also
  matches `/`, so a monorepo can pass `bundles/*/Resources/build-dist/*`) and
  list only the Studio sources and the build configuration under `paths` of the
  `push` trigger, so the archive commit never starts another run. Reference:
  [cors-gmbh/pimcore-legacy-bundles](https://github.com/cors-gmbh/pimcore-legacy-bundles)
  and the CoreShop bundles.
- **Push access to the release branch.** Where a ruleset requires pull requests,
  `GITHUB_TOKEN` cannot push. Passing `gh_app_id`/`gh_app_private_key` (the CORS
  CD Bot) makes the commit with the app's installation token instead; the app is
  a bypass actor on those rulesets. Without them the job falls back to the default
  token and fails loudly if the push is refused.

## Migration from GitLab

### Variable mapping

| GitLab Variable | GitHub Input | Default |
|---|---|---|
| `PHP_VERSION` | `php-version` | `8.4` |
| `DOCKER_BASE_VERSION` | `docker-base-version` | — |
| `NGINX_VERSION` | `nginx-version` | — |
| `ALPINE_VERSION` | `alpine-version` | — |
| `APP_ENV` | `app-env` | `staging` |
| `PROD_BRANCH` / `STAGING_BRANCH` | Use `github.ref_name` in caller | — |
| `TEST_PHPSTAN` | `phpstan` | `false` |
| `TEST_PSALM` | `psalm` | `false` |
| `TEST_LINT_TWIG` | `lint-twig` | `true` |
| `TEST_LINT_YAML` | `lint-yaml` | `true` |
| `TEST_LINT_CONTAINER` | `lint-container` | `true` |
| `GCP_URL` / `REGISTRY_URL` | `gcp-registry-url` / `gcp-registry-path` | GHCR by default |
| `CD_CHART_REPO` | `cd-repo` | — |
| `COMPOSER_AUTH` | `secrets.composer_auth` | — |
| `GOOGLE_ARTIFACT_REGISTRY` | `secrets.gcp_credentials` | — |
| `CD_PUSH_TOKEN` | `secrets.cd_push_token` | — |

### Migration steps

1. Create `.github/workflows/ci.yaml` in your project using the examples
2. Set required secrets in GitHub repo settings (Settings → Secrets → Actions)
3. Remove the GitLab CI include from `.gitlab-ci.yml`
4. If using GCP registry: set `registry: gcp` and pass `gcp_credentials`
5. If migrating to GHCR: set `registry: ghcr` (default), no extra credentials needed

### Secrets to configure

**All projects:**
- `COMPOSER_AUTH` — Composer auth.json for private packages

**Projects with GCP registry:**
- `GOOGLE_ARTIFACT_REGISTRY` — Base64-encoded GCP service account key

**Projects with manifest update:**
- `CD_PUSH_TOKEN` — PAT with write access to the CD/manifest repo
- OR: configure a GitHub App and set `GH_APP_ID` (variable) + `GH_APP_PRIVATE_KEY` (secret)

### Maintenance page

`project-ci.yaml` also builds the project's maintenance page, so a project only keeps
the page itself:

```
.maintenance/
  index.html      required
  style.css …     optional, anything index.html references
```

On push, after the tests, the job `maintenance` copies `.maintenance/` onto
`ghcr.io/cors-gmbh/maintenance-page:1` (a static server on distroless, port 8085, answers
503 with `index.html` and serves the referenced files) and pushes it as
`<registry>/maintenance:<branch>-<sha8>`, the same tag as the Pimcore image. The manifest
update waits for it.

- The base image is a public package (its source repo is private), so no per-repo access
  grant is needed.
- A repo that still has its own `.maintenance/Dockerfile` is skipped with a notice, so its
  own maintenance workflow keeps building until the switch. Switching = deleting
  `.maintenance/{Dockerfile,server.go,go.mod,go.sum}` and `.github/workflows/maintenance.yaml`.
- `maintenance: false` turns the job off, `maintenance-base-image` pins another base.

## Repo access

For **private** repos calling these workflows, enable access in this repo:

Settings → Actions → General → Access → "Accessible from repositories in the `cors-gmbh` organization"

No GitHub Teams plan required.

## Examples

See `examples/` for complete caller workflow files:

- `project-ci.yaml` — Standard Pimcore project (GHCR)
- `project-ci-gcp.yaml` — Pimcore project with GCP Artifact Registry
- `bundle-ci.yaml` — Pimcore bundle (test only)
