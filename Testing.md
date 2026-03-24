# Testing

## Stack

| Tool | Purpose |
|---|---|
| [Jest](https://jestjs.io) via `jest-expo` preset | Test runner |
| [React Native Testing Library](https://callstack.github.io/react-native-testing-library/) v13 | Component rendering and interaction |
| `@testing-library/jest-native` | Extra matchers (`toBeVisible`, etc.) |

Config: [`jest.config.js`](https://github.com/Medina-Collective/mobile-app/blob/main/jest.config.js)

---

## Running Tests

```bash
# Run all tests (watch mode)
npm test

# Run with coverage report
npm run test:coverage

# Run a specific file
npx jest src/components/ui/__tests__/Button.test.tsx
```

---

## Coverage

**Threshold:** 80% across branches, functions, lines, and statements — enforced in CI.

**Coverage is collected from:** `src/**/*.{ts,tsx}` minus:
- Index/barrel files (no logic)
- Type definitions
- Test files themselves
- `src/services/**` and `src/store/**` (native/network deps — integration tested)
- `src/features/**/hooks/**`
- `src/theme/**` (pure design tokens)

Coverage report is generated as LCOV (`coverage/lcov.info`) and uploaded to SonarCloud.

---

## Test Structure

```
src/
├── components/
│   ├── layout/
│   │   └── __tests__/
│   │       └── Screen.test.tsx
│   └── ui/
│       └── __tests__/
│           ├── BackButton.test.tsx
│           ├── Button.test.tsx
│           ├── Card.test.tsx
│           ├── Input.test.tsx
│           └── Text.test.tsx
├── features/
│   └── auth/
│       └── __tests__/
│           └── auth.schema.test.ts
└── utils/
    └── __tests__/
        ├── formatting.test.ts
        └── storage.test.ts
```

---

## Conventions

**Unit tests** (pure logic — schemas, utilities): plain Jest, no render environment needed.

**Component tests** (UI): use RNTL `render` + `fireEvent`. Mock native modules at the top of the file using `jest.mock()`. Use `require()` inside mock factories (not imports) — Jest hoists `jest.mock()` calls above imports.

**What not to test:**
- Design tokens and theme files
- Barrel `index.ts` re-exports
- Navigation wiring in `app/` screens (covered by E2E / manual testing)

---

## Mocking Conventions

```ts
// Native modules — use require() inside the factory
jest.mock('react-native-safe-area-context', () => {
  /* eslint-disable @typescript-eslint/no-require-imports */
  const ReactModule = require('react');
  const { View } = require('react-native');
  /* eslint-enable @typescript-eslint/no-require-imports */
  return {
    SafeAreaView: ({ children, ...props }) =>
      ReactModule.createElement(View, props, children),
  };
});

// Expo Router
jest.mock('expo-router', () => ({
  useRouter: () => ({ back: jest.fn(), push: jest.fn() }),
}));

// Expo vector icons
jest.mock('@expo/vector-icons', () => ({
  Ionicons: () => null,
}));
```
