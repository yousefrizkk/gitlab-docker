# 🚀 vprofile — GitLab CI/CD Pipeline

> ⚠️ **This is a fork.** The original application source code belongs to the open-source project [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project).  
> The only files **I added** to this fork are:
> - `.gitlab-ci.yml` — the full CI/CD pipeline definition
> - `README.md` — this documentation

All other code (Java source, Maven config, Dockerfiles, etc.) is open-source and credited to the original authors.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Pipeline Architecture](#pipeline-architecture)
- [Stages Breakdown](#stages-breakdown)
- [Variables & Secrets](#variables--secrets)
- [Trigger Rules](#trigger-rules)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)

---

## Overview

This project demonstrates a complete **GitLab CI/CD pipeline** built on top of the open-source [vprofile](https://github.com/hkhcoder/vprofile-project) Java web application.

> 📌 The application code is **not mine** — I forked it as a base to practice and showcase GitLab CI/CD. My contribution is purely the pipeline configuration (`.gitlab-ci.yml`) and this documentation.

**Key features:**
- ✅ Maven build & artifact management
- ✅ Automated unit testing + code quality checks (Checkstyle)
- ✅ Filesystem security scanning with **Trivy**
- ✅ Multi-stage Docker build & push to GitLab Container Registry
- ✅ Automatic failure notifications
- ✅ Smart trigger rules — no unnecessary pipeline runs

---

## Pipeline Architecture

```
Push to main / MR / Manual
         │
         ▼
┌─────────────────┐
│   build-job     │  ← Maven build → .war artifact
└────────┬────────┘
         │ needs: build-job
    ┌────┴────┐
    ▼         ▼
┌──────┐  ┌──────────────┐
│ test │  │security-scan │  ← Run in PARALLEL
└──────┘  └──────┬───────┘
                 │ needs: security-scan
                 ▼
         ┌──────────────────┐
         │ docker-build-    │  ← Build & push image
         │   publish        │
         └──────────────────┘
         
  (On any failure)
         ▼
┌──────────────────┐
│notify-on-failure │
└──────────────────┘
```

---

## Stages Breakdown

### 🔨 Stage 1 — `build`

**Job:** `build-job`  
**Image:** `maven:3.9.9-eclipse-temurin-17`

Compiles the Java application using Maven and packages it as a `.war` file.

| Config | Value |
|--------|-------|
| Command | `mvn install` |
| Artifact | `target/*.war` |
| Artifact retention | `always` (even on failure) |

```yaml
artifacts:
  paths:
    - target/*.war
  when: always
```

---

### 🧪 Stage 2 — `test`

**Job:** `test-job`  
**Image:** `maven:3.9.9-eclipse-temurin-17`  
**Depends on:** `build-job`

Runs unit tests and static code analysis.

| Command | Purpose |
|---------|---------|
| `mvn test` | Run all unit tests |
| `mvn checkstyle:checkstyle` | Enforce code style rules |

---

### 🛡️ Stage 3 — `security`

**Job:** `security-scan`  
**Image:** `aquasec/trivy:latest`  
**Depends on:** `build-job`

Scans the entire filesystem for known vulnerabilities in OS packages and libraries.

```bash
trivy fs \
  --format json \
  --exit-code 0 \
  --vuln-type os,library \
  --output trivy-report.json .
```

> ℹ️ `--exit-code 0` means the pipeline continues even if vulnerabilities are found — the report is saved as an artifact for review.

| Config | Value |
|--------|-------|
| Output | `trivy-report.json` |
| Artifact retention | `always` |

---

### 🐳 Stage 4 — `docker`

**Job:** `docker-build-publish`  
**Image:** `docker:latest`  
**Services:** `docker:dind`  
**Depends on:** `security-scan`

Builds a Docker image using a multi-stage Dockerfile and pushes it to the GitLab Container Registry, tagged with the commit SHA for full traceability.

```bash
docker build \
  -f Docker-files/app/multistage/Dockerfile \
  -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .

docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```

| Variable | Value |
|----------|-------|
| `DOCKER_TLS_CERTDIR` | `""` (disabled for dind) |
| `IMAGE_TAG` | `$CI_COMMIT_SHA` |

---

### 🚨 Stage 5 — `notify`

**Job:** `notify-on-failure`  
**Trigger:** `when: on_failure`

Fires automatically if any upstream job fails. Extend this job to send Slack, email, or webhook notifications.

---

## Variables & Secrets

| Variable | Type | Description |
|----------|------|-------------|
| `PROJECT_NAME` | Plain | Application name (`vprofile`) |
| `JAVA_OPTS` | CI Variable | JVM options, mapped from `$JAVA_OPTIONS` |
| `MASK` | Masked CI Variable | Sensitive secret, never logged |
| `CI_REGISTRY` | Predefined | GitLab Container Registry URL |
| `CI_REGISTRY_USER` | Predefined | Registry login username |
| `CI_REGISTRY_PASSWORD` | Predefined | Registry login password |
| `CI_REGISTRY_IMAGE` | Predefined | Full image path in registry |
| `CI_COMMIT_SHA` | Predefined | Commit SHA used as image tag |

> ⚠️ **Never hardcode secrets.** Use GitLab's **masked CI/CD variables** for all sensitive values.

---

## Trigger Rules

The pipeline uses explicit `rules` to control when jobs run:

| Condition | Runs? |
|-----------|-------|
| Push to `main` branch | ✅ Yes |
| Merge Request event | ✅ Yes |
| Manual trigger from Web UI | ✅ Yes |
| Any other event | ❌ No |

This prevents unnecessary pipeline executions on feature branches or tag events.

---

## Prerequisites

- GitLab account with a project repository
- GitLab Container Registry enabled
- GitLab CI/CD variables configured:
  - `JAVA_OPTIONS`
  - `MY_SECRET`
- A `Docker-files/app/multistage/Dockerfile` present in the repo
- Java project with a valid `pom.xml`

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd vprofile
   ```

2. **Configure CI/CD variables** in GitLab:  
   `Settings → CI/CD → Variables`

3. **Push to `main`** to trigger the pipeline:
   ```bash
   git push origin main
   ```

4. **Monitor** the pipeline under:  
   `CI/CD → Pipelines`

5. **Review the Trivy report** artifact after the security stage completes.

---

## Project Structure

```
├── .gitlab-ci.yml              # Pipeline definition
├── pom.xml                     # Maven project config
├── src/
│   ├── main/                   # Application source
│   └── test/                   # Unit tests
├── Docker-files/
│   └── app/
│       └── multistage/
│           └── Dockerfile      # Multi-stage Docker build
└── README.md
```

---

## Technologies Used

| Tool | Version | Purpose |
|------|---------|---------|
| GitLab CI/CD | — | Pipeline orchestration |
| Maven | 3.9.9 | Build & dependency management |
| Eclipse Temurin | 17 | Java runtime |
| Trivy | latest | Security vulnerability scanner |
| Docker | latest | Container build & publish |
| Docker-in-Docker | — | Containerized Docker builds |

---

## 📄 Attribution & License

- **Original project:** [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project) — open-source, all rights belong to the original authors.
- **My additions:** `.gitlab-ci.yml` and `README.md` — added for learning and demonstration purposes only.

---

> Built with ❤️ as part of a GitLab CI/CD learning project.
