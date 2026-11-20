Technologies used for the mobile app: [Kotlin Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html), [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform/#compose-multiplatform), [Ktor](https://ktor.io/). The source is in [`number-verification/mobile-application`](https://github.com/infobip/network-apis/tree/master/number-verification/mobile-application). Most of the logic is shared between Android and iOS in `shared/src/commonMain`, and platform-specific code is in `androidMain` and `iosMain`.

The app never calls Infobip directly. All its requests go to the enterprise backend under `/napi`, with the same `Authorization` header. The flows are shown in the [API flow diagram](API-flow-diagram).

To verify a number with a redirect-based flow (SMV or CAMARA Number Verification), the app has to:
1. [Switch the device to a cellular network](#switch-the-device-to-a-cellular-network)
2. [Initiate the request and follow redirects](#initiate-the-request-and-follow-redirects)
3. [Poll the result](#poll-the-result)

The whole sequence is in [`VerificationRepository`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/commonMain/kotlin/com/infobip/napi/repository/VerificationRepository.kt). The app uses these backend endpoints:
* `GET /napi/verify/{smv|nv}/{msisdn}` starts the verification
* `GET /napi/verify/result/{token}` fetches the verification result
* `GET /napi/device-address`, only when debug is enabled in the app settings. It is called over the cellular network right before the verify request and shows the device address the backend sees.

For SIM-based Number Verification, see [SIM-based Number Verification](#sim-based-number-verification-nv-20).

## Switch the device to a cellular network

The redirects to the network operator **must** go over a cellular network, because the operator identifies the subscriber by the mobile data connection. The app switches to cellular before it sends the verify request and switches back once the redirects finish. This way the initial request also goes over cellular, which SMV requires for some countries (for example Brazil, Germany and the United Kingdom).

This is platform-specific, behind the [`CellularController`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/commonMain/kotlin/com/infobip/napi/network/CellularController.kt) interface.

### Android
[`AndroidCellularController`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/androidMain/kotlin/com/infobip/napi/network/AndroidCellularController.kt) uses [`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager):
1. Build a `NetworkRequest` with the `TRANSPORT_CELLULAR` transport type and the `NET_CAPABILITY_INTERNET` capability.
2. Call `requestNetwork` with a `NetworkCallback` and a 5 second timeout.
3. In `onAvailable`, call `bindProcessToNetwork(network)` so that all following connections of the process use the cellular network.
4. When done, unregister the callback and call `bindProcessToNetwork(null)` to return to the system default network.

### iOS
iOS has no public API for forcing a request over cellular while Wi-Fi is connected. [`ManualCellularController`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/commonMain/kotlin/com/infobip/napi/network/ManualCellularController.kt) reports that a manual switch is required, and the app asks the user to turn off Wi-Fi and use mobile data before verifying.

## Initiate the request and follow redirects

**Once the device is on a cellular network**, the app sends the verify request. The response contains the token, which is needed for polling, and optionally `deviceRedirectUrl`.

If there is a redirect URL, [`RedirectFollower`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/commonMain/kotlin/com/infobip/napi/network/RedirectFollower.kt) follows the chain manually rather than relying on the HTTP client:
* send a GET to the current URL, attaching the cookies collected so far in the chain
* store any `Set-Cookie` headers from the response
* if the status is a redirect (3xx), resolve the `Location` header against the current URL and repeat, up to 10 redirects
* otherwise stop. The chain is successful if the final status is 2xx, or if the final response comes from the backend (same host and port as `backendDomain`, path under `/napi`), because the backend then reports the actual outcome on the result endpoint.

For SMV the chain ends at Infobip. For CAMARA Number Verification it ends on the backend's `/napi/verify/camara-authorize-complete`.

## Poll the result

After the redirects, the app returns to the default network and polls `GET /napi/verify/result/{token}` up to 15 times, every 2 seconds (`AppConfig.POLLING_RETRY_LIMIT` and `AppConfig.pollingRetryInterval`). `204` means the result is not available yet. `200` returns `{token, result, errorDescription}`, where `result` is `VALID`, `INVALID` or `ERROR`. Polls that fail in transit or with a `5xx` are retried. A `4xx` stops the polling.

## SIM-based Number Verification

SIM-based Number Verification is Android only: on iOS the app does not show the SIM-based operations. The app does not switch to the cellular network for it, because Android's `CredentialManager` talks to the network operator itself. The sequence is in [`SimBasedRepository`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/commonMain/kotlin/com/infobip/napi/repository/SimBasedRepository.kt), and the platform code in [`AndroidSimCredentialController`](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/shared/src/androidMain/kotlin/com/infobip/napi/network/AndroidSimCredentialController.kt).

To verify a phone number, the app:
1. Reads the carrier ID (`TelephonyManager.simCarrierId`) of every active SIM. On Android 10 and later it reads one per active subscription, on Android 9 only the default SIM, and below Android 9 none. Unknown carrier IDs are dropped. With no carrier ID the verification fails before any backend call.
2. Sends `{carrierIds}` to `POST /napi/sim-based/verify/dcql` and receives `{nonce, carrierId, credentialRequest}`.
3. Passes `credentialRequest` unchanged to `CredentialManager.getCredential` as a `GetDigitalCredentialOption`. The OS gets a temporary token from the operator over GSMA TS.43, authenticated with the SIM, and returns a `DigitalCredential`.
4. Takes the `vp_token` from the credential JSON (`data.vp_token`, the first entry of its first value) without reading it. If the JSON has an `error` or `error_description` instead, the verification fails with that error.
5. Sends `{vpToken, phoneNumber}` to `POST /napi/sim-based/verify` and receives `{verified}`. There is no polling.

Get phone number follows the same steps with `POST /napi/sim-based/device-phone-number/dcql` and `POST /napi/sim-based/device-phone-number`, which returns `{phoneNumber}`.

For the `CredentialManager` details, see the [SIM-based Number Verification developer guide](https://github.com/infobip/network-apis/blob/master/number-verification-2.0/docs/Developer_guide_for_NV2_Infobip.md).
