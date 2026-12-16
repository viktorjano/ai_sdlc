# 8164 — Implementation plan: OID4VP wallet authentication POC

Source: [intent.md](./intent.md). This is an initial implementation plan; the provider's exact same-device handoff and direct-token response contract remain integration validation items.

## Spike status (2026-12-15)

- Added a dedicated testserver menu entry and authentication FLOW for a launch-only probe.
- ArcUI's sign-in button launches a configured OpenID4VP URI through React Native `Linking`; the URI scheme is restricted to schemes declared by the supplied wallet APK.
- The probe URI (`openid4vp://authorize`) is only for checking Android intent resolution. It is not a verifier-generated presentation request and will not complete authentication.
- A local `POST /flows` smoke test returned the expected `OID4VP_POC` authentication definition.
- Focused wallet-launch and auth tests pass; both testserver JSON5 definitions parse and changed files pass Prettier.
- On-device confirmation remains pending: Android Debug Bridge finds no attached devices, and the verifier's actual request URI has not been supplied.

## 1. Confirm integration contract

- [x] Inspect ArcUI's native OAuth flow and the current `asset-mobile-testserver` flow format; identify the minimal extension points without changing existing login behavior.
- [ ] Confirm the verifier's same-device OpenID4VP request format and the wallet URI/app-link used to invoke it.
- [ ] Confirm that the verifier returns an access token directly to a native Android client, and document the exact callback/response mechanism and required redirect registration.
- [ ] Confirm the supplied client configuration, `user-sd` credential format, selective-disclosure request, and token format with the verifier/demo owners.
- [ ] Record any provider incompatibility as a blocked assumption and revise this plan before implementing a fallback.
- [x] Inspect the supplied wallet APK manifest; it declares VIEW handlers for `openid4vp`, `eudi-openid4vp`, `mdoc-openid4vp`, and `haip-vp` schemes.

## 2. Define the testserver FLOW

- [x] Compare `_olddefs/authentication.js` with representative current definitions under `asset-mobile-testserver/flows/`.
- [x] Add a dedicated authentication FLOW using the current structure and the supplied verifier configuration.
- [x] Keep the existing testserver definitions and authentication modes available.
- [x] Smoke-test that the development server returns the expected login screen definition to ArcUI.

## 3. Implement ArcUI Android authentication

- [x] Add a launch-only sign-in path for the OID4VP prototype while preserving Basic and existing OAuth 2.0 behavior.
- [ ] Implement the verifier-supported same-device wallet handoff using the registered Android URI/app-link contract.
- [ ] Receive the verifier-issued access token using the confirmed direct-token response mechanism and store/use it through ArcUI's existing authentication state/header path where appropriate.
- [ ] Keep raw-token logging restricted to a non-production debug path; do not log tokens in production.
- [ ] Handle cancellation, wallet unavailable, verifier rejection, malformed callback, and missing/invalid token as explicit authentication failures.
- [ ] Do not implement `autoUserInfo` or refresh behavior unless the provider contract requires it; the supplied settings disable both for this POC.

## 4. Verification

### Automated

- [x] Add focused tests for wallet URI validation and launch behavior.
- [ ] Add tests for OID4VP configuration parsing, successful token receipt, and failure/cancellation handling when the provider contract is known.
- [ ] Verify existing Basic and OAuth 2.0 authentication tests continue to pass.
- [ ] Run the full Jest suite if shared sign-in/authentication components are changed.
- [x] Run Prettier checks on changed files.

### Manual Android POC

- [ ] Install the non-production `asset` build and supplied EU Wallet debug APK on the same Android device.
- [ ] Issue the test credential through the existing Keycloak QR flow and confirm it is present in the wallet.
- [ ] Start login in ArcUI and confirm the wallet opens through the verifier-supported same-device handoff.
- [ ] Present the credential, complete verifier validation, and confirm ArcUI receives a non-empty access token.
- [ ] Inspect the token using a trusted method and confirm the expected issuer/format where available. Do not upload a live bearer token to an untrusted public checker.
- [ ] Confirm cancellation/failure returns control to ArcUI with an error and that existing login modes remain usable.

## 5. Completion criteria

- [ ] The testserver serves the dedicated current-format FLOW.
- [ ] The Android `asset` POC completes same-device wallet presentation and ArcUI receives the verifier-issued access token.
- [ ] Automated checks pass and manual on-device results are recorded.
- [ ] Any unverified assumptions or provider limitations are documented; no API authorization call is required for this POC.
