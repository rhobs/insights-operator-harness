# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a structured workspace (harness) for the OpenShift Insights Operator ecosystem. It aggregates related projects as Git submodules under `projects/`.

## Documentation

- https://ccx.pages.redhat.com/ccx-docs/
- **Enhancement proposals** (architecture/design/feature decisions): https://github.com/openshift/enhancements/tree/master/enhancements/insights
- [development/CONTRIBUTING.md](development/CONTRIBUTING.md) — contribution workflows for the projects in this harness

## Task workflow

This harness tracks in-progress work as local files, separate from the submodules:

- `templates/{spec,plan,execution}.md` — templates for defining a task, agreeing a plan, and tracking execution
- `tasks/<task-name>/` — gitignored, local working copy of the above for an in-progress task (see `tasks/README.md`)
- `completed/` — gitignored; finished task directories are moved here
- `.agents/skills/` — harness-wide skills (as opposed to project-specific skills under `projects/<name>/.claude/skills/`)

Jira and GitHub PRs remain the record of truth; nothing under `tasks/` or `completed/` is committed.

## CI configuration

`projects/release` is a submodule of [openshift/release](https://github.com/openshift/release), the monorepo that defines Prow/ci-operator test jobs (presubmits, postsubmits, periodics) for OpenShift component repos. Use it to fix, update, or add CI jobs for the projects in this harness.

| Project | CI config (in `projects/release`) | Generated Prow jobs |
|---------|-----------|----------------------|
| insights-operator | `ci-operator/config/openshift/insights-operator/` | `ci-operator/jobs/openshift/insights-operator/` |
| insights-runtime-extractor | `ci-operator/config/openshift/insights-runtime-extractor/` | `ci-operator/jobs/openshift/insights-runtime-extractor/` |
| deployment-validation-operator | `ci-operator/config/app-sre/deployment-validation-operator/` | `ci-operator/jobs/app-sre/deployment-validation-operator/` |

Workflow for changing CI:
1. Edit the relevant `ci-operator/config/<org>/<repo>/<org>-<repo>-<branch>.yaml` file (never hand-edit `ci-operator/jobs/`, it's generated).
2. From `projects/release`, run `make update` to regenerate Prow jobs and metadata, then `make checkconfig` to validate.
3. Reusable multi-stage test steps/chains/workflows live under `projects/release/ci-operator/step-registry/`; search there (or use the repo's `/step-finder` skill) before adding new ones.
4. See `projects/release/CLAUDE.md` for the full set of conventions (variant `__periodics.yaml` files, `config-brancher` for branching release configs, etc).

## Integration tests

Integration tests for insights-operator and insights-runtime-extractor:
https://gitlab.cee.redhat.com/ccx/insights-operator-tests

Integration tests for deployment-validation-operator:
https://gitlab.cee.redhat.com/ccx/deployment-validation-operator-tests

## Related repositories

- **openshift/api — Insights CRDs** (`InsightsDataGather`, `DataGather`): https://github.com/openshift/api/tree/master/insights

## Submodules

| Path | Upstream | Language |
|------|----------|----------|
| `projects/insights-operator` | github.com/openshift/insights-operator | Go |
| `projects/insights-runtime-extractor` | github.com/openshift/insights-runtime-extractor | Rust + Go |
| `projects/deployment-validation-operator` | github.com/app-sre/deployment-validation-operator | Go |
| `projects/release` | github.com/openshift/release | Prow/ci-operator config (YAML) |
| `projects/origin` | github.com/openshift/origin | Go |

Clone with submodules:
```bash
git clone --recurse-submodules <url>
# or after cloning:
git submodule update --init --recursive
```

Update a submodule to latest upstream:
```bash
git submodule update --remote projects/<name>
```

## Per-project commands

### insights-operator (`projects/insights-operator`)
```bash
make build       # compile
make run         # run locally (uses config/local.yaml by default)
make test        # run unit tests
make unit        # go test -race ./...
make lint        # golangci-lint
make githooks    # set up git hooks
```

### insights-runtime-extractor (`projects/insights-runtime-extractor`)
Multi-component repo: `fingerprints` (Rust), `extractor` (Rust), `exporter` (Go).
```bash
IMAGE_REGISTRY=quay.io/<user> make build-image   # build both container images
make unit-tests      # Go unit tests (exporter + fingerprints)
make rust-unit-tests # Rust unit tests (extractor)
make lint            # check extractor
make e2e-test        # build image then run e2e
```

### deployment-validation-operator (`projects/deployment-validation-operator`)
```bash
make go-build      # build binary (vendors modules first) into build/_output/bin/
make test          # unit tests
make lint          # golangci-lint
make coverage      # coverage script used by CI
make docker-build  # container image
make validate      # fail if the worktree has extra artifacts
```

Run the binary locally (metrics on port 8383):
```bash
POD_NAMESPACE="deployment-validation-operator" WATCH_NAMESPACE="" \
  NAMESPACE_IGNORE_PATTERN='^(openshift.*|kube-.*)$' \
  build/_output/bin/deployment-validation-operator \
  --kubeconfig=$HOME/.kube/config --zap-devel
```

## Architecture

**insights-operator** gathers anonymized OpenShift cluster configuration and reports it to Red Hat Insights. It runs as a standard cluster operator and produces an archive of gathered data.

**insights-runtime-extractor** provides runtime container inspection as a feature integrated into the Insights Operator. It runs as a two-container pod:
- `extractor` container: a privileged coordinator that enters container process namespaces and runs `fingerprints` executables to extract runtime info, paired with an `extractor_server` TCP server that triggers extraction on demand.
- `exporter` container: an HTTP server that triggers the extractor, reads results from a shared volume, and returns a JSON payload.

**deployment-validation-operator** (from app-sre) runs kube-linter checks against cluster workloads and exposes failed checks as Prometheus gauges on port 8383. It does not mutate objects and has no CRDs. Insights Operator scrapes Services labeled `name=deployment-validation-operator` and stores the `deployment_validation_operator_` metrics at `config/dvo_metrics` in the archive. Workload names are replaced with UIDs when DVO runs in `openshift-deployment-validation-operator`.

**release** (`projects/release`, a.k.a. `openshift/release`) is not a runtime component — it is the CI configuration monorepo. It defines the ci-operator/Prow test jobs that build, test, and gate the three components above (see [CI configuration](#ci-configuration)).

**origin** (`projects/origin`, a.k.a. `openshift/origin`) is not a runtime component either — it's the source of the `openshift-tests` binary and the OpenShift Tests Extension (OTE) framework (see `pkg/test/extensions` and `docs/test_extensions.md` in that submodule). This is where external test binaries, including insights-operator's own, get registered as OTE extensions so they can run as part of the standard OpenShift e2e suite.
