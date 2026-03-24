# CI/CD Workflows

The project has three GitHub Actions workflows. All are located in [`.github/workflows/`](https://github.com/Medina-Collective/mobile-app/tree/main/.github/workflows).

---

## 1. CI — `ci.yml`

**Triggers:** Pull requests and pushes to `main` and `dev`.

**What it does:**

| Step | Command | Purpose |
|---|---|---|
| Lint | `npm run lint` | ESLint + Prettier — enforces code style and catches common errors |
| Typecheck | `npm run typecheck` | `tsc --noEmit` — catches TypeScript errors without emitting files |
| Test | `CI=true npm run test:coverage` | Jest with coverage — enforces the 80% threshold across branches, functions, lines, and statements |

**Behaviour:**
- Uses `concurrency` to cancel in-progress runs on the same branch when a new push arrives — saves CI minutes.
- Any step failure blocks the PR from merging.

---

## 2. SonarQube Cloud — `sonar.yml`

**Triggers:** Pull requests and pushes to `main` and `dev`.

**What it does:**

1. Checks out the repo with full history (`fetch-depth: 0`) so SonarCloud can compute blame data and correctly identify new vs existing code.
2. Runs `npm run test:coverage` to generate `coverage/lcov.info`.
3. Uploads the LCOV report to SonarCloud via the pinned `sonarqube-scan-action`.

**Quality gate (configured in SonarCloud — "Sonar way" profile):**

| Condition | Threshold |
|---|---|
| Coverage on new code | ≥ 80% |
| New bugs | 0 |
| New vulnerabilities | 0 |
| Security hotspots reviewed | 100% |
| Duplication on new code | ≤ 3% |

**Important:** SonarCloud's **Automatic Analysis must be disabled** in the project settings (`Administration → Analysis Method`). The CI-based analysis is the source of truth because it includes the coverage report.

**Required secret:** `SONAR_TOKEN` — generated in SonarCloud under `My Account → Security`.

---

## 3. EAS Build — `eas-build.yml`

**Triggers:** Pushes to `main` and `dev` only (not PRs — to avoid burning EAS build credits).

**What it does:**

| Branch | Profile | Output |
|---|---|---|
| `main` | `production` | App Store / Play Store distribution build, auto-increments version |
| `dev` | `preview` | Internal APK (Android) + Simulator build (iOS) for testing |

**Build profiles** (defined in [`eas.json`](https://github.com/Medina-Collective/mobile-app/blob/main/eas.json)):

```json
{
  "development": { "developmentClient": true, "distribution": "internal" },
  "preview":     { "android": { "buildType": "apk" }, "ios": { "simulator": true } },
  "production":  { "autoIncrement": true }
}
```

**Required secret:** `EXPO_TOKEN` — generated at [expo.dev](https://expo.dev) under `Account → Access Tokens`. Add it to GitHub under `Settings → Secrets and variables → Actions`.

**Note:** Builds run on Expo's infrastructure, not the GitHub runner. The runner just queues the build and waits. The 60-minute timeout covers the full EAS queue + build time.

---

## Workflow Summary

```
PR opened / push
│
├── CI (ci.yml)
│   ├── Lint
│   ├── Typecheck
│   └── Test + Coverage threshold
│
├── SonarQube (sonar.yml)
│   ├── Test + generate LCOV
│   └── Upload to SonarCloud → Quality Gate
│
└── EAS Build (eas-build.yml)  ← push to main/dev only
    ├── main → production build (App Store)
    └── dev  → preview build (internal testing)
```

---

## Adding a New Workflow

1. Create `.github/workflows/<name>.yml`
2. Follow the existing patterns: `concurrency` group to cancel stale runs, `timeout-minutes`, `actions/checkout@v4`, `actions/setup-node@v4` with `cache: npm`
3. Pin any third-party actions to a full commit SHA (SonarCloud's security hotspot rule `S7637`)
