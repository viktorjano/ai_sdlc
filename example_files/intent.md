# 8164 — ArcUI OID4VP wallet authentication POC

> Status: Intent captured 2026-12-15. Ready for planning. Direct access-token delivery is the POC assumption; exact verifier and wallet handoff details remain to be validated.

## Problem

ArcUI currently supports basic and OAuth 2.0 authentication. The POC should extend ArcUI to authenticate using a verifiable credential already held in an EU Wallet, with the credential presented to the FIWARE VC Verifier.

The POC will use `asset-mobile-testserver` to serve an authentication FLOW in the current flow format. The old `_olddefs/authentication.js` definition is the starting reference, not the target format.

## Intended flow

1. Before login, the user obtains a verifiable credential from a Keycloak issuer by scanning its issuer QR code. The credential is stored in the wallet. The demonstrated credential is described as `user-sd` with selected disclosure; its exact format and verifier requirements are to be confirmed.
2. The user opens ArcUI on an Android device with the EU Wallet installed and selects Login.
3. ArcUI hands the presentation request to the wallet on the same device. The wallet presents the stored credential to the verifier.
4. The verifier validates the presentation, including its signature against trusted issuer DIDs, and authorizes the user.
5. The verifier returns an access token directly to ArcUI. The wallet presents the credential; it is not assumed to issue ArcUI's access token.

The web demo displays a verifier QR code for the wallet to scan. ArcUI and the wallet will be on the same device, so the POC requires an app-to-app handoff rather than requiring the wallet to scan a QR displayed on that same device. The supplied debug wallet APK declares Android VIEW handlers for OpenID4VP-related schemes, including `openid4vp` and `eudi-openid4vp`. This is evidence that wallet invocation by URI may be possible, but does not establish the verifier's exact request URI or compatibility.

## Configuration supplied for the POC

```text
authority: https://provider-verifier.dff.atb-bremen.de/services/stack-and-track-client
clientId: stack-and-track-client
scope: openid learcredential
autoUserInfo: false
triggerRefreshWhenIdTokenExpired: false
```

These settings were used by another application and proposed for ArcUI. Preserve the values for the initial POC unless provider integration evidence requires a correction. Their mapping to ArcUI's native authentication library must be determined during implementation; do not assume Angular-specific options have direct equivalents.

## Goals and acceptance

- Add a dedicated OID4VP authentication FLOW to `asset-mobile-testserver`, using the current flow-definition structure.
- Add the ArcUI Android `asset` POC path to launch the installed wallet on the same device, complete credential presentation with the verifier, and receive the verifier-issued access token.
- Treat successful receipt of the actual provider-issued access token as the POC outcome. The token is expected, but not yet confirmed, to be a JWT. Manual token inspection is in scope; calling a protected API is not.
- Keep existing Basic and OAuth 2.0 login behavior unchanged.
- Limit the POC to Android and the non-production verifier/wallet environment.
- Raw token logging may be enabled only for non-production debugging. Do not enable it in production builds.

## Scope

**In scope**
- ArcUI authentication configuration and Android wallet handoff/token receipt needed for this POC.
- A modern authentication FLOW in `asset-mobile-testserver`, based on `_olddefs/authentication.js` and the existing `flows/` conventions.
- Focused automated tests for configuration and token receipt, plus on-device validation with the supplied wallet and a test credential.

**Out of scope**
- iOS support.
- Changes to the Keycloak credential-issuance flow.
- Changes to the verifier service or its DID trust configuration.
- Calling the Supply Chain API or validating API authorization.
- Replacing or regressing existing Basic and OAuth 2.0 authentication.

## Assumptions and validation items

- **Direct token delivery:** The POC will target direct delivery of the verifier-issued access token to ArcUI, as agreed for this plan. The exact response mechanism and Android callback/handoff contract are not yet known and must be checked against the verifier.
- **Same-device wallet invocation:** Use the verifier-supported OpenID4VP wallet URI/app-link mechanism. The wallet APK's intent filters support investigating this approach; they do not prove which URI format or request profile the verifier uses.
- **Verifier role:** The verifier validates the wallet's presentation and issues the access token to ArcUI. The wallet does not issue ArcUI's token.
- **Token format:** JWT is likely but unconfirmed. Identify how to distinguish successful token receipt from a token that is valid for this verifier. A non-production token must not be submitted to an untrusted public checker.
- **Configuration compatibility:** Confirm that the supplied authority, client ID, scope spelling, and disabled options are accepted for this native Android client. Determine which options are supported by ArcUI's authentication library.
- **Credential compatibility:** Confirm the wallet's `user-sd` credential format and selective-disclosure request are accepted by the verifier.

## POC evidence

- ArcUI on the `asset` Android build launches the installed EU Wallet from the login flow without requiring the same device to scan its own screen.
- The wallet completes presentation of the previously issued test credential.
- ArcUI receives the access token from the verifier and can expose it in the non-production debug path for the user's manual inspection.
- Existing authentication modes continue to work.
