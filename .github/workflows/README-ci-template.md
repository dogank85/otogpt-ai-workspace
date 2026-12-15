# Product repository CI template

Start PR workflows with checkout, read-only permissions, and each repo's pinned SDK and dependency setup. Run test jobs on every PR. Run credentialed SonarQube analysis on trusted revisions and the Sentry step in an approved release workflow.

## API

Run `dotnet test` in the PR job on a runner with Docker for Testcontainers PostgreSQL.

```yaml
steps:
  - run: dotnet restore
  - run: dotnet test --no-restore
```

For the trusted analysis job, check out full history and restore the repo's pinned `dotnet-sonarscanner` tool from its .NET tool manifest. Configure the GitHub quality gate for the analyzed revisions. Add the scanner's region option if your organization uses the US region.

```yaml
steps:
  - run: dotnet tool restore
  - name: Analyze with SonarQube Cloud
    env:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      SONAR_ORG: ${{ vars.SONAR_ORG }}
      SONAR_PROJECT_KEY: ${{ vars.SONAR_PROJECT_KEY }}
    run: |
      dotnet sonarscanner begin /k:"$SONAR_PROJECT_KEY" /o:"$SONAR_ORG" /d:sonar.token="$SONAR_TOKEN"
      dotnet build --no-incremental
      dotnet sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```

## Flutter mobile

```yaml
steps:
  - run: flutter pub get
  - run: flutter analyze
  - run: flutter test
```

## React admin

This example assumes npm and a `package-lock.json`. Match the repo's package manager and scripts.

```yaml
steps:
  - run: npm ci
  - run: npm run lint
  - run: npm test -- --run
  - run: npm run typecheck
```

## Sentry release

Add this step after building the approved release with full Git history available. Set the SDK's release identifier to the same value the action uses. Upload matching source maps or debug symbols through the product repo's release workflow.

```yaml
steps:
  - uses: getsentry/action-release@v3
    env:
      SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
      SENTRY_ORG: ${{ vars.SENTRY_ORG }}
      SENTRY_PROJECT: ${{ vars.SENTRY_PROJECT }}
    with:
      release: ${{ github.sha }}
```
