# Code Quality

## ESLint

Config: [`.eslintrc.js`](https://github.com/Medina-Collective/mobile-app/blob/main/.eslintrc.js)

**Rule sets:**
- `expo` — Expo-recommended rules
- `@typescript-eslint/recommended` — TypeScript strict rules
- `react-hooks/recommended` — hooks rules + React Compiler compatibility warnings
- `react-native` — unused styles, no inline styles
- `prettier` — formatting enforced as lint errors (not just warnings)

**Key rules:**

| Rule | Level | Why |
|---|---|---|
| `@typescript-eslint/no-explicit-any` | error | Forces proper typing |
| `@typescript-eslint/no-floating-promises` | error | Prevents unhandled async errors |
| `@typescript-eslint/consistent-type-imports` | error | Keeps import style uniform |
| `react-native/no-unused-styles` | error | Catches dead StyleSheet entries |
| `no-console` | warn | Allows `console.warn/error`, blocks `console.log` |

**Run locally:**
```bash
npm run lint
```

---

## TypeScript

Config: [`tsconfig.json`](https://github.com/Medina-Collective/mobile-app/blob/main/tsconfig.json)

Strict flags enabled on top of `expo/tsconfig.base`:
- `strict`
- `noImplicitAny`
- `strictNullChecks`
- `noUncheckedIndexedAccess`
- `exactOptionalPropertyTypes`

**Run locally:**
```bash
npm run typecheck
```

---

## Prettier

Formatting is enforced via the `prettier/prettier` ESLint rule — formatting errors fail CI just like lint errors. Run auto-fix with:

```bash
npx prettier --write .
```

---

## SonarCloud

Project: [Medina-Collective/mobile-app](https://sonarcloud.io/project/overview?id=Medina-Collective_mobile-app)

Config: [`sonar-project.properties`](https://github.com/Medina-Collective/mobile-app/blob/main/sonar-project.properties)

**Analysed sources:** `app/`, `src/`

**Excluded from analysis:** `node_modules/`, `coverage/`, `.expo/`, `assets/`, `src/**/index.ts`

**Excluded from coverage:** `app/**` screens (navigation wiring — integration tested, not unit tested), type definitions, test files themselves.

See [[CI-CD Workflows]] for the full quality gate conditions.
