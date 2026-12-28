# SODAR FX — iOS + Android + Web source

A cross-platform Expo / React Native application for the SODAR FX educational trading project.

## What is included

- Shared iOS, Android and web codebase using Expo Router.
- Dark SODAR FX dashboard and six sections: Overview, Markets, Signals, Journal, Learn, Settings.
- Public Deriv WebSocket market-data connection.
- Active-symbol discovery and forex filtering.
- `contracts_for` lookup on the selected symbol; demo order is blocked unless the requested CALL/PUT type appears in the returned contract list.
- Live tick subscription and basic candle aggregation.
- Bollinger Bands (20, 2).
- Educational liquidity-sweep + short-term structure heuristic.
- Deriv Options demo connection using the documented REST OTP workflow.
- Strict demo URL check: authenticated WebSocket URL must contain `/ws/demo`.
- Manual demo proposal → buy workflow, requiring the user to press the button.
- SecureStore token storage on iOS/Android; web credential storage intentionally disabled.
- Local trade journal and preferences.

## Important scope / honesty

This is a functional source-code foundation, not a published App Store or Google Play app and not a hosted service. It has not been connected to the owner's Deriv account in this environment. The user must register a Deriv API application, configure its App ID and generate a suitable PAT or OAuth flow. Never share tokens in chat.

The app uses Deriv Options contracts (CALL/PUT), not MT5 forex CFD orders. CALL/PUT contracts have stake and expiry terms; they are not conventional forex buy/sell limit or stop orders.

The strategy is an educational heuristic, not a validated institutional SMC/ICT engine. It uses the latest available candles and a simplified sweep/previous-candle structure proxy. It is not a probability model and does not guarantee returns.

The `maxDailyLoss` setting is currently saved as a preference but is not a broker-side enforced loss lock. Before any live use, a secure server-side risk ledger, settlement reconciliation, duplicate-order protection, audit logs, app review, security review, and extensive demo testing are required. Real account URLs are blocked in the supplied app. Do not remove that safeguard casually.

A client-only mobile app cannot guarantee unattended 24/7 strategy execution because iOS and Android may suspend background apps. A continuously-running custom strategy needs a backend/managed runtime. The included app is designed for user-supervised demo execution.

## Requirements

- Node.js 20 or newer
- npm
- Expo CLI via `npx`
- iOS: macOS with Xcode for local native builds, or EAS Build
- Android: Android Studio or EAS Build
- Web: modern browser

## Run

```bash
npm install
npx expo start
```

Then:
- Press `i` for iOS simulator (macOS/Xcode)
- Press `a` for Android emulator
- Press `w` for web
- Scan the Expo QR code with Expo Go on a physical device for development.

## Build native binaries

Install EAS CLI and configure an Expo account:

```bash
npm install -g eas-cli
eas login
eas build:configure
eas build --platform all
```

You need an Apple Developer account for App Store/TestFlight distribution and a Google Play developer account for Play distribution. EAS Build can create installable development/preview builds; store publication still requires signing, store listings, privacy disclosures, review and compliance.

## Deriv API setup

1. Visit https://developers.deriv.com/ and sign in.
2. Register a new API application. Use the supported PAT app type for a native client, or OAuth for a production web onboarding flow.
3. Generate a Personal Access Token with the least required permissions (trade scope for demo order placement).
4. In SODAR FX > Settings, enter:
   - App ID
   - Deriv Options demo account ID
   - PAT
5. Tap **Connect demo account**.
6. The app calls:
   `POST https://api.derivws.com/trading/v1/options/accounts/{accountId}/otp`
   using Bearer authorization and `Deriv-App-ID`.
7. The returned WebSocket URL is checked for `/ws/demo`. If Deriv returns a real-account URL, the app refuses the connection.
8. Confirm the demo balance is visible. Then enable demo execution in Settings.
9. A demo contract still requires a valid signal and a manual press of **PLACE DEMO CONTRACT**.

Official docs:
- API overview: https://developers.deriv.com/docs/intro/api-overview/
- Complete workflow: https://developers.deriv.com/docs/workflows/
- Active symbols: https://developers.deriv.com/docs/data/active-symbols/
- Contracts for: https://developers.deriv.com/docs/data/contracts-for/
- Proposal: https://developers.deriv.com/docs/trading/proposal/
- Buy: https://developers.deriv.com/docs/trading/buy/

## Symbol verification

The app requests `active_symbols: "brief"` from Deriv and only presents the returned instruments whose display name includes "forex". It does not hardcode EURUSD etc. as confirmed tradable. Deriv's `contracts_for` endpoint is documented and should be added to the next verification pass for each exact returned underlying symbol before enabling each pair in a release build.

## Production work still required

- Full candle history subscription/reconnection and robust multi-timeframe candle aggregation.
- Contract availability lookup (`contracts_for`) per selected symbol and supported duration/type.
- A production OAuth 2.0 Authorization Code + PKCE flow with registered HTTPS redirect URI.
- Server-side token exchange and secret management for web deployments.
- Server-side risk engine, realised daily P/L and loss lock.
- Contract settlement/portfolio reconciliation and robust journal status updates.
- Persistent database and export.
- Push notifications.
- Automated unit/integration tests, security review, accessibility and performance testing.
- Native app icon/splash assets and store compliance.

## Cloud build handoff

See `CLOUD_BUILD_GUIDE.md` for the phone-friendly GitHub Codespaces + EAS cloud-build procedure. Android preview is configured to produce an APK; Android production produces an AAB. An Expo account login and unique EAS project ID are still required before EAS can start a build. iPhone physical-device distribution requires Apple signing/provisioning; TestFlight/App Store distribution requires Apple Developer Program membership.
