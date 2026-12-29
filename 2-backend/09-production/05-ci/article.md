# Continuous integration with GitHub Actions

**Continuous integration** (CI) means every change is built and tested automatically, on a clean machine, before it's merged. It catches "works on my machine" problems, broken tests and forgotten files within minutes, and it's standard practice in every professional team.

## A workflow for a Maven project

GitHub Actions runs **workflows** defined in YAML files under `.github/workflows/`. Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "25"
          cache: maven

      - name: Build and test
        run: ./mvnw --batch-mode verify
```

What happens on every push to `main` and every pull request:

1. GitHub starts a fresh Linux machine.
2. `checkout` fetches your code.
3. `setup-java` installs JDK 25 and caches downloaded Maven dependencies between runs.
4. `./mvnw verify` compiles, runs all tests and builds the JAR. If anything fails, the run fails.

The result appears as a check on the pull request. For Gradle, use `cache: gradle` and `./gradlew build`.

## Testcontainers in CI

GitHub's Ubuntu runners have Docker installed, so [Testcontainers](info:testcontainers) tests work without any extra setup.

## Requiring CI to pass

In the repository settings, add a **branch protection rule** (or ruleset) for `main`:

- require pull requests before merging,
- require the CI check to pass,
- optionally require a review.

Now nothing reaches `main` without a green build.

## Building and pushing a container image

A second job can build the Docker image after tests pass on `main` and push it to a registry, such as GitHub Container Registry:

```yaml
  image:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

Tagging images with the commit SHA makes every deployed version traceable to its exact code. From here, **continuous delivery** deploys that image to a staging environment automatically, and to production after approval.

## Secrets

Credentials such as registry passwords and cloud keys go into **Settings → Secrets and variables → Actions**, and are referenced as `${{ secrets.NAME }}`. They're hidden in logs. Never put them in the workflow file.

## Good practices

- **Keep CI fast.** Cache dependencies; run slow end-to-end suites separately if needed. A build that takes 30 minutes gets ignored.
- **Fix red builds immediately.** A broken `main` blocks everyone.
- **Add checks gradually**: formatting (Spotless), static analysis, dependency vulnerability scanning (GitHub's Dependabot alerts), test coverage reports.
- **Pin action versions** (`@v5`) so upgrades are deliberate.

## Summary

- CI builds and tests every change on a clean machine.
- A GitHub Actions workflow with `setup-java` and `./mvnw verify` covers most Java projects; Testcontainers works out of the box.
- Protect `main` so only changes with a passing build can merge.
- Extend the pipeline to build and push images, and keep secrets in GitHub's secret store.
