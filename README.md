# Secure CI/CD Pipeline: Jenkins + Docker + DevSecOps Gates

A Jenkins pipeline, running entirely in Docker, that takes every Git push through automated security and quality checks. Bad commits (hardcoded secrets, insecure Dockerfiles, vulnerable dependencies, poor code quality) are stopped within seconds, and only images that pass every gate are published to Docker Hub.

```
Git push -> Gitleaks -> Hadolint -> Unit Tests -> Build Image -> Trivy -> SonarQube -> Push to Docker Hub (main only)
```

## Problem statement

Shipping a container image usually means trusting that nobody committed a secret, that the Dockerfile follows best practice, and that no dependency has a known CVE. Manual review misses these. This project automates the checks ("shift left") so the cheapest checks run first and a bad commit fails fast, before an image is ever built or published.

## Architecture

| Component | Role |
|---|---|
| GitHub | Source repo; Multibranch Pipeline scans every branch |
| Jenkins (Docker) | Orchestrator; runs the `Jenkinsfile` on each branch |
| Docker socket (mounted) | Lets Jenkins start sibling containers for scanners and builds |
| Gitleaks | Secret detection |
| Hadolint | Dockerfile linting |
| pytest (in Docker build) | Unit tests run inside a `test` build stage |
| Trivy | Image and dependency vulnerability scan |
| SonarQube Community + PostgreSQL | Static code analysis and quality gate |
| Docker Hub | Registry; receives images from `main` only |

## Tech stack and versions

| Tool | Version |
|---|---|
| Host VM | Lubuntu 26.04 on VMware |
| Docker Compose | v5.6.1 |
| Jenkins | 2.541.3 (`jenkins/jenkins:lts-jdk17` base) |
| SonarQube | Community Build 26.11 |
| SonarScanner CLI | 8.4 |
| Trivy | v0.76 (`aquasec/trivy:latest`) |
| Gitleaks | `zricethezav/gitleaks:latest` |
| Hadolint | `hadolint/hadolint:latest` |
| App | Python 3.12-slim, Flask 3.0.3, gunicorn 23.0.0, pytest 8.3.3 |
| Base image OS | Debian 13 (trixie) |

## Environment and storage

**VM:** 2 vCPU, RAM raised from 3.8 GB to about 5 GB when SonarQube was added, 4 GB swap file, 40 GB disk.

| Storage / network | Purpose |
|---|---|
| `jenkins_jenkins_home` volume | Jenkins jobs, credentials, plugins, build history |
| `sonar_db` volume | SonarQube PostgreSQL data |
| `sonar_data`, `sonar_extensions`, `sonar_logs` volumes | SonarQube search index, plugins, logs |
| `trivy-cache` volume | Trivy vulnerability DB (about 135 MB), keeps scans fast |
| `jenkins_default` network | Lets the scanner container reach `sonarqube:9000` |

| Port | Service |
|---|---|
| 8080 | Jenkins UI |
| 9000 | SonarQube UI |
| 5000 | Sample Flask app |

Kernel setting required by SonarQube: `vm.max_map_count=262144`.

Final image size: about 200 MB.

## Repository layout

```
.
├── app.py                      # Flask app (/, /health, /add/<a>/<b>)
├── test_app.py                 # Unit tests
├── requirements.txt            # Runtime dependencies (pinned)
├── requirements-dev.txt        # Test dependencies
├── Dockerfile                  # Multi-stage: base -> test -> final
├── Jenkinsfile                 # The pipeline
├── sonar-project.properties    # SonarQube project settings
└── infra/                      # Jenkins image + docker-compose (Jenkins, SonarQube, Postgres)
```

## Dockerfile highlights

- Multi-stage build: tests run in a separate `test` stage, so pytest never ships in the final image.
- Slim base image, non-root user (`appuser`, UID 10001), `HEALTHCHECK` in JSON form.
- `zlib1g` upgraded explicitly to pick up a patched package.
- gunicorn instead of Flask's development server.

## Pipeline stages

| # | Stage | Tool | Fails the build when |
|---|---|---|---|
| 1 | Checkout | Git | Repo cannot be fetched |
| 2 | Secret Scan | Gitleaks | A secret pattern is found in the repo |
| 3 | Dockerfile Lint | Hadolint | Any warning or error (info is allowed) |
| 4 | Unit Tests | pytest in `--target test` | A test fails |
| 5 | Build Image | `docker build --pull` | Build error |
| 6 | Image Scan | Trivy (HIGH, CRITICAL, `--ignore-unfixed`) | A fixable HIGH/CRITICAL vulnerability exists |
| 7 | Code Quality | SonarQube (`qualitygate.wait=true`) | The quality gate fails |
| 8 | Push Image | Docker Hub | Runs on `main` only, after all gates pass |

Reports (`gitleaks.json`, `trivy.json`) are archived on every build, even failed ones.

Design choices:
- **Cheapest checks first** so bad commits fail in seconds.
- **`--ignore-unfixed`** so the gate blocks only what can actually be patched.
- **Secrets stay in Jenkins credentials** (`github-token`, `dockerhub`, `sonar-token`) and are masked in logs.

## Proof it works

Each gate was tested with a deliberately bad branch. The "later stages skipped" lines in every failing log show that a bad commit never reaches a built image.

| Branch | Planted problem | Result |
|---|---|---|
| `main` | none | All stages pass, image pushed |
| `bad-secret` | Hardcoded API key in `config.py` | Fails at **Gitleaks**; later stages skipped |
| `bad-dockerfile` | `python:latest` and unpinned `apt-get install` | Fails at **Hadolint** (DL3007, DL3008) |
| `bad-dependency` | Old Werkzeug 3.0.1 and gunicorn 21.2.0 | Fails at **Trivy** (CVE-2024-34069, CVE-2024-1135, CVE-2024-6827) |

### Branch overview

One green branch (`main`) and three red branches, each blocked by a different gate. Failing builds take 11 to 36 seconds, while a full passing build takes longer, because the cheapest checks run first.

![Jenkins branch list: main green, three bad branches red](docs/branches.png)

### Gate 1: Gitleaks blocks a hardcoded secret (`bad-secret`)

Gitleaks finds a `generic-api-key` in `config.py` line 1 and reports `leaks found: 1`. The value is shown as `REDACTED` (`--redact`) so the secret never lands in the build log. Hadolint, Unit Tests and Build Image are then skipped.

![bad-secret build blocked at Gitleaks](docs/bad-secret.png)

### Gate 2: Hadolint blocks a bad Dockerfile (`bad-dockerfile`)

Gitleaks passes (no secret on this branch), then Hadolint flags **DL3007** (`latest` tag) and **DL3008** (unpinned apt packages), and the build stops before tests and image build.

The log also shows DL3025 (shell-form `HEALTHCHECK`). That branch was created before the same issue was fixed on `main`, which is a real example of Problem 7 below.

![bad-dockerfile build blocked at Hadolint](docs/bad-dockerfile.png)

### Gate 3: Trivy blocks vulnerable dependencies (`bad-dependency`)

The image builds and tests pass, but Trivy reports `Total: 3 (HIGH: 3, CRITICAL: 0)`, all with fixed versions available: Werkzeug 3.0.1 (fix 3.0.3) and gunicorn 21.2.0 (fix 22.0.0).

![bad-dependency build blocked by Trivy](docs/bad-dependency.png)

### The clean path: `main` passes every gate

The Trivy summary for `main` build #11: the Debian base and every Python package show **0** vulnerabilities (with `--ignore-unfixed`, so only fixable issues are counted).

![main build #11 Trivy report summary, all zero](docs/main-trivy.png)

The end of the same build: the image is pushed to Docker Hub as `:11` and `:latest`, the Docker credentials are removed, reports are archived, and the build ends in `Finished: SUCCESS`.

![main build #11 push and Finished SUCCESS](docs/main-pass.png)

### SonarQube quality gate

SonarQube analysed the app (13 lines of Python) and the quality gate shows **Passed**.

Two security findings were flagged and reviewed:

| Finding | Decision |
|---|---|
| Binding the web server to all interfaces (`0.0.0.0`) | Intentional: a container must listen on all interfaces for port mapping, and production runs under gunicorn |
| CSRF protection rule | False positive: the rule targets Django, while this is a Flask app with no forms or sessions |

The gate still passes because the default quality gate judges only new code.

![SonarQube overview: quality gate passed, 2 security findings](docs/sonar.png)

### Published image on Docker Hub

The published image `vedikakulkarni23/secure-app:latest` (about 46.6 MB compressed). The layer list confirms the hardening from the Dockerfile: `USER appuser` (non-root), `HEALTHCHECK`, and gunicorn as the entry point.

![Docker Hub image layers for secure-app:latest](docs/dockerhub.png)

## Setup (summary)

1. Prepare a VM with 4 GB+ RAM (5 GB recommended with SonarQube), install Docker and Compose.
2. `sudo sysctl -w vm.max_map_count=262144` and persist it in `/etc/sysctl.d/99-sonar.conf`.
3. In `infra/`: create `.env` with `DOCKER_GID=$(getent group docker | cut -d: -f3)`, then `docker compose up -d --build`.
4. Open Jenkins (`:8080`), install Docker Pipeline and HTML Publisher plugins.
5. Add credentials: `github-token` (username/password), `dockerhub` (username/token), `sonar-token` (secret text).
6. In SonarQube (`:9000`): create project `secure-app`, generate a token.
7. Create a Multibranch Pipeline pointing at this repo.

## Problems faced and fixes

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `fallocate: Text file busy` | Swap file already active | `swapoff`, recreate at 4 GB, `swapon` |
| 2 | `docker run` DNS timeout | VM resolver not answering | Set public DNS in systemd-resolved |
| 3 | Files created in the wrong folder | Ran `cd` with no path, landed in `~` | Moved files; always check `pwd` first |
| 4 | Test stage failed on build | Typos in `test_app.py` | Fixed; the Docker test stage caught them |
| 5 | Jenkins stuck "sleeping" | Anonymous GitHub API limit (60/h) | Added a GitHub token credential |
| 6 | Wrong credential form | "GitHub App" kind selected | Use "Username with password" |
| 7 | Hadolint DL3025 on own Dockerfile | Shell-form `HEALTHCHECK CMD` | Switched to JSON form |
| 8 | Gitleaks passed a fake key | Low-entropy or placeholder-looking value | Used a high-entropy test value |
| 9 | Scanners saw an empty folder | `-v` paths resolve on the host, not inside Jenkins | `--volumes-from jenkins` plus `-w $WORKSPACE` |
| 10 | Jenkinsfile would not parse | Mismatched quotes, then a missing brace | Fixed; check brace counts before pushing |
| 11 | Old Flask pin broke tests | Unpinned transitive Werkzeug | Pinned Flask 3.0.3 with older Werkzeug/gunicorn for the test branch |
| 12 | Green `main` turned red | New zlib CVE got a fix | `docker build --pull` plus explicit `zlib1g` upgrade |
| 13 | `dockerhub` credential not found | Not created yet | Added the credential with the exact ID |
| 14 | SonarQube unreachable | Port mapped as 9090 | Corrected to `9000:9000` |
| 15 | A Docker volume was deleted | Cleanup mistake | Restored from a VM snapshot |

## Security notes and limitations

- **Docker socket is mounted into Jenkins.** Anyone who can run builds effectively has root on the host. Acceptable in a personal lab; production should use isolated or rootless build agents.
- SonarQube Community has no branch analysis, so all branches share one project.
- The default quality gate judges only new code.
- Coverage is 0% because no coverage report is passed to Sonar.
- Default `sonar`/`sonar` database credentials are for lab use only.
- The SonarQube gate was demonstrated passing on `main`; a blocking demo is future work.

## Future work

- `bad-code` branch (command injection) to show the SonarQube gate blocking.
- Feed pytest coverage into SonarQube.
- Jenkins Configuration as Code for one-command rebuilds.
- Kubernetes deployment with manifest scanning and rollback.
- Slack or email alerts, parallel scan stages, SBOM generation.

## Demo video

Link: _add here_

## Author

Vedika Kulkarni
