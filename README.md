# SpeedMath Coach

SpeedMath Coach is an offline/local-only mental math practice application designed to help users build faster arithmetic habits, sharpen logical agility, and keep minds active through timed drills and clean, instant feedback. 

The application is designed for offline, local-first practice. Storage, permissions, data-safety declarations, and offline behavior must be verified against the exact source and installed build; no app should be described as providing an absolute privacy guarantee.

## Features

- **Drills & Custom Operations:** Set addition, subtraction, multiplication, division, or mixed parameters.
- **Adaptive Speed Run Mode:** Answer math questions under pressure with a racing progress bar.
- **Instant Response Feedback:** Highly optimized responsive layout with large touch targets.
- **Private local analytics:** Track daily counts, accuracy percentages, and average solution speeds over time.

---

## Technical Stack & Configuration

The application is built using standard:
- **React (Vite)** with TypeScript
- **Tailwind CSS** for design system responsiveness
- **Capacitor CLI** for iOS (Xcode) and Android (Android Studio) shell synchronization

### Prerequisites

You need standard Node.js installed locally to build and run the development pipeline. No external backend databases or AI credentials (like Gemini or Google AI Studio keys) are required.

### Installation

1. Install project dependencies securely:
   ```bash
   npm ci
   ```

2. Run the local development server:
   ```bash
   npm run dev
   ```

---

## Mobile Build Pipeline

### 1. Verification
Before syncing with Capacitor, run the custom mobile readiness verifier:
```bash
npm run verify:mobile
```
The script performs **source-level readiness checks** for supported configuration, assets, and project wiring. It cannot certify a native binary, rule out store-review rejection, or replace Google Play / App Store Connect provider evidence.

### 2. Generate Native Brand Assets
To automatically generate a full suite of responsive, valid, binary-safe PNG icon and splash screen resources:
```bash
npm run generate:brand-assets
npx @capacitor/assets generate
```

### 3. Build & Capacitor Sync

For Android:
```bash
# Sync web assets and Capacitor configuration to the Android shell
npm run sync:android
```

For iOS (Requires macOS / Xcode for compilation):
```bash
# Sync web assets and Capacitor configuration to the iOS shell
npm run sync:ios
```

---

## Local Development Verification
You can also run standard inspection scripts to confirm Capacitor sync integrity and package parameters:
- `npx cap doctor` - Reports local Capacitor/native environment health; platform-specific checks require the corresponding toolchain
- `npm run verify:mobile` - Runs repository-defined source and asset checks; see the script for its actual assertions


## Versioned release and documentation authority

- Android: see [GPCG-001 signed-AAB evidence and release gate](docs/GPCG-001-android-release.md), plus the repository's [Android release workflow](.github/workflows/android-release-aab.yml). These describe exact-build evidence and review controls, **not** automated Google Play publication authorization.
- iOS: consult [Xcode/Capacitor guidance](XCODE-GUIDE.md) and the [iOS/TestFlight workflow](.github/workflows/ios-testflight.yml). A successful native build or CI run is not App Store Connect acceptance or release approval.
- Product/brand assets and privacy/support documents are independently versioned. Confirm compiled app identifiers, permissions, version codes, and deployed URLs against actual store records before submitting an update.
- Earlier provider inspection reported production `1.1.1` / Android `versionCode 7`, and a later `versionCode 8` candidate. That is a dated historical observation in the [GPCG-001 document](docs/GPCG-001-android-release.md), **not a current store status assertion**. Do not reuse version codes or infer publication without fresh Play Console evidence.
- The repository's current scripts are defined in [package.json](package.json); availability of a command or a green local check is not a production certification.

_Last README documentation review: 2026-11-28. No store-provider or installed-device state was changed or verified by this edit._
