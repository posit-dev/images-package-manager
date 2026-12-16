# Repository Guide

## Repository Overview

Posit Package Manager container image built with [Posit Bakery](https://github.com/posit-dev/images-shared/tree/main/posit-bakery). Contains `package-manager` (Standard/Minimal variants). Supports multi-platform builds (amd64/arm64).

Before changing Bakery templates, versions, or CI workflows, follow the [Bakery skill](https://github.com/posit-dev/images-shared/blob/main/plugins/bakery/skills/bakery/SKILL.md).

## Sibling Repositories

This project is part of a multi-repo ecosystem for Posit container images. **Read the
AGENTS.md in each affected sibling repo before making changes there.**

Do not make changes directly on `main`; use a topic branch.

- `../images-shared/` - Posit Bakery CLI tool for building, testing, and managing container images. Jinja2 templates, macros, and shared build tooling.
- `../images/` - Meta repository with documentation, design principles, and links across all image repos.
- `../images-examples/` - Examples for using and extending Posit container images.
- `../helm/` - Helm charts for Posit products: Connect, Workbench, Package Manager, and Chronicle.

## Product Naming

| Current Name | Legacy Name | ENV Prefix | Legacy Prefix |
|---|---|---|---|
| Posit Package Manager | RStudio Package Manager | `PPM_` | `RSPM_` |
| Posit Connect | RStudio Connect | `PCT_` | `RSC_` |
| Posit Workbench | RStudio Workbench | `PWB_` | `RSW_`, `RSP_` |

## Image: package-manager

Two variants:

- **Standard** (`std`, primary) — includes R and Python. Goss tests with 10s startup wait.
- **Minimal** (`min`) — base image for customers to extend.

Supports multi-platform builds: `linux/amd64` and `linux/arm64`.

**Key env vars** (set in Containerfile, consumed by `startup.sh`):
- `PPM_LICENSE` — license key (falls back to `RSPM_LICENSE`)
- `PPM_LICENSE_SERVER` — floating license server URL (falls back to `RSPM_LICENSE_SERVER`)
- `PPM_LICENSE_FILE_PATH` — path to license file, default `/etc/rstudio-pm/license.lic` (falls back to `RSPM_LICENSE_FILE_PATH`)
- `PPM_STARTUP_DEBUG` — set to `1` for verbose startup logging

All license env vars are unset after activation to prevent child process inheritance.

## Template Pipeline

**Always edit Jinja2 templates in `template/`, never rendered files in version directories.**

After changing templates, re-render: `bakery update files`

```
package-manager/
├── template/                          # EDIT THESE
│   ├── Containerfile.ubuntu2204.jinja2
│   ├── Containerfile.ubuntu2404.jinja2
│   ├── Containerfile.ubuntu2604.jinja2
│   ├── deps/
│   │   ├── python_requirements.txt.jinja2
│   │   ├── ubuntu-22.04_packages.txt.jinja2
│   │   ├── ubuntu-24.04_packages.txt.jinja2
│   │   └── ubuntu-26.04_packages.txt.jinja2
│   ├── scripts/
│   │   ├── install_package_manager.sh.jinja2
│   │   └── startup.sh.jinja2
│   └── test/goss.yaml.jinja2
├── 2025.12/                           # Rendered (do not edit)
├── 2025.09/
└── ...
```

Rendered version directories contain `.min` and `.std` variants of each Containerfile
(e.g., `Containerfile.ubuntu2404.min`, `Containerfile.ubuntu2404.std`).

### Macros imported in templates

```jinja2
{%- import "apt.j2" as apt -%}
{%- import "python.j2" as python -%}
{%- import "r.j2" as r -%}
```

No `quarto.j2` — Package Manager doesn't ship Quarto.

### Template variables

- `Image.Version`, `Image.Variant`, `Image.OS`, `Image.IsDevelopmentVersion`
- `Dependencies.python`, `Dependencies.R` (lists of version strings)
- `Path.Version`, `Path.Image`

## Build and Test

```bash
# Install bakery and goss
just init

# Preview the build plan
bakery build --plan

# Build all images
bakery build

# Build a specific version/variant
bakery build --image-name package-manager --image-version 2025.12.0 --image-variant Standard

# Build for a specific platform
bakery build --image-name package-manager --image-platform linux/arm64

# Run goss tests
bakery dgoss run

# Re-render templates after changes
bakery update files
```

## CI Workflows

All workflows call shared reusable workflows from `images-shared`:

| Workflow | What it builds | Shared workflow |
|---|---|---|
| `production.yml` | Production versions (excludes dev) | `bakery-build-native.yml` |
| `development.yml` | Dev versions only (preview + daily streams) | `bakery-build-native.yml` |

Both workflows use `bakery-build-native.yml` for native multi-platform builds (amd64 + arm64).
Images push to `docker.io/posit` and `ghcr.io/posit-dev` on main merges and scheduled runs.
Dev images push to AWS ECR.

For CI failure diagnosis, see [CONTRIBUTING.md](CONTRIBUTING.md#diagnose-a-build-failure).

## Helm Integration

The corresponding Helm chart is `rstudio-pm` in `../helm/charts/rstudio-pm/`.

- Chart `appVersion` in `Chart.yaml` drives the default image tag
- Image tag pattern: `{appVersion}-{os}` (e.g., `2025.12.0-ubuntu-24.04`)
- `values.yaml` references `ghcr.io/posit-dev/package-manager`

When bumping image versions, coordinate updates to the helm chart's `appVersion`.

## Release lifecycle and OS policy

Follow the invariants in the bakery skill (https://github.com/posit-dev/images-shared/blob/main/plugins/bakery/skills/bakery/SKILL.md#12-release-lifecycle-and-os-policy-public-docs); never state an end date for Ubuntu 22.04; do not hand-edit the generated `image-lifecycle` block.
