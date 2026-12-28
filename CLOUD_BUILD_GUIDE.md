# SODAR FX — cloud build handoff

This project is prepared for Expo Application Services (EAS). Cloud builds cannot be started until the owner signs in to their own Expo account and links this project to that account. Do not send passwords, Expo access tokens, Apple credentials, Google credentials, or Deriv tokens to anyone in chat.

## What is preconfigured

- EAS build profiles: `development`, `preview`, and `production`.
- Android preview profile outputs an installable APK.
- Android production profile outputs an AAB for Google Play.
- iOS preview and production profiles are configured for EAS cloud builds.
- `eas` helper scripts are included in `package.json`.
- A GitHub Codespaces dev container is included so the owner can use a browser-based terminal from a phone/tablet without owning a computer.

## Owner actions required (cannot be performed by the developer without account access)

1. Create/sign in to an Expo account at https://expo.dev/signup.
2. Create a private GitHub repository and upload this project folder. Keep it private because it contains the app's source code and may later contain configuration files. Never commit secrets.
3. Open the repository in GitHub Codespaces (Code → Codespaces → Create codespace). Codespaces availability and billing depend on the GitHub account.
4. In the Codespaces terminal run:

   ```bash
   eas login
   eas build:configure
   ```

   Sign in through the browser prompt. This links the project and writes the unique EAS project ID into `app.json` under `expo.extra.eas.projectId`.

5. Run the Android preview build:

   ```bash
   npm run build:android:preview
   ```

6. When the build finishes, open the EAS build URL and download the APK to the Android device.
7. For an iPhone build, run:

   ```bash
   npm run build:ios:preview
   ```

   EAS will ask for Apple signing/provisioning setup. Physical-device ad hoc installation normally requires Apple Developer Program membership and device registration. TestFlight/App Store distribution also requires Apple Developer Program membership.

8. To build both platforms after signing is configured:

   ```bash
   npm run build:all:preview
   ```

## Before first build

- Check the Expo SDK dependency compatibility with `npx expo install --check`.
- Run `npx expo-doctor` and `npm run typecheck`; resolve all errors before distribution.
- The current project has not been compiled or tested against a live Deriv account in this environment. Build success is not a guarantee that Deriv authentication or contract placement works.
- Add a valid app icon and splash assets before store submission.

## SODAR FX safety and scope

The supplied application is an educational, user-supervised demo prototype. It uses Deriv Options CALL/PUT contracts, not MT5 forex CFD orders. Its SMC/ICT logic is a simplified heuristic, not a validated institutional strategy. Demo URL safeguards must remain enabled. Do not use real funds. The saved daily-loss preference is not a broker-enforced risk lock. The app does not provide unattended 24/7 trading.

## Required account ownership

The user must personally create and control Expo, GitHub, Apple Developer (if iOS physical-device distribution is wanted), Google Play Console (if Play Store publishing is wanted), and Deriv accounts. The developer cannot accept legal terms or complete identity/payment checks on the user's behalf.
