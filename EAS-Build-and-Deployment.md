# EAS Build & Deployment

## Prerequisites

- [Expo account](https://expo.dev) under the `wisoumss-organization` org
- EAS CLI installed: `npm install -g eas-cli`
- `EXPO_TOKEN` secret set in GitHub repository settings

## Project Link

The project is linked to Expo via the `projectId` in `app.json`:

```json
"extra": {
  "eas": {
    "projectId": "727f2b4c-db63-4a55-b4d7-af4145da08f2"
  }
}
```

---

## Running Builds Locally

```bash
# Log in
eas login

# Preview build (internal testing)
eas build --platform all --profile preview

# Production build
eas build --platform all --profile production
```

## Build Profiles

| Profile | Android | iOS | Distribution |
|---|---|---|---|
| `development` | Dev client | Dev client | Internal |
| `preview` | APK | Simulator | Internal |
| `production` | AAB | IPA | App Store / Play Store |

---

## Release Flow

```
feature/* → dev → main
                   │
                   └── EAS Build (production)
                          ├── iOS → App Store Connect
                          └── Android → Play Store
```

Merging to `main` automatically queues a production build. Submission to the stores is a separate manual step via `eas submit` (not yet automated).

---

## Submitting to Stores

Once a production build completes:

```bash
# iOS
eas submit --platform ios --latest

# Android
eas submit --platform android --latest
```

Store credentials (App Store Connect API key, Google Play service account) must be configured in the EAS dashboard or via `eas credentials`.
