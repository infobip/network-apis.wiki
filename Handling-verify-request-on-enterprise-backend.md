Technologies used for the enterprise backend: [Kotlin](https://kotlinlang.org/), [Spring Boot](https://spring.io/projects/spring-boot). The source is in [`number-verification/backend`](https://github.com/infobip/network-apis/tree/master/number-verification/backend). The [backend README](https://github.com/infobip/network-apis/blob/master/number-verification/backend/README.md) lists all endpoints and configuration.

The backend is the only component that calls the Infobip API. It sends every request with the `Authorization` header value from `INFOBIP_AUTHORIZATION_HEADER_VALUE`, including the scheme (for example `App <api-key>`).

The mobile app talks to the backend under `/napi`. The backend authenticates the app with a Bearer token from `POST /napi/oauth2/token` (client credentials grant) or with Basic credentials (see [`AuthController`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/api/AuthController.kt) and [`AuthorizationInterceptor`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/api/auth/AuthorizationInterceptor.kt)). The token endpoint, the SMV callback and the CAMARA redirect target are not authenticated, because Infobip and the device redirect chain call them. This authentication is illustrative only. Replace it with your own authorization service.

The flows are shown in the [API flow diagram](API-flow-diagram).

To support the redirect-based flows (SMV and CAMARA Number Verification), the backend has to:
1. [Resolve the device IP address (SMV)](#resolve-the-device-ip-address-smv)
2. [Start the verification](#start-the-verification)
3. [Receive the result](#receive-the-result)
4. [Provide a polling endpoint to the mobile app](#provide-a-polling-endpoint-to-the-mobile-app)

## Resolve the device IP address (SMV)

SMV needs the IP address and port of the device as seen from the internet. [`IpAddress.kt`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/utils/IpAddress.kt) resolves them from the `HttpServletRequest`:
* without a proxy (`VERIFY_USING_PROXY=false`): `remoteAddr` and `remotePort` are the device address, so no further resolving is needed
* behind a reverse proxy or load balancer (`VERIFY_USING_PROXY=true`): the last entry of the `X-Forwarded-For` header is used, as `ip:port` (IPv6 as `[ip]:port`). The proxy has to append the client address to this header. If it does not include a port, the backend sends port `0`.

`GET /napi/device-address` returns the address the backend resolved, which helps with debugging proxy setups.

## Start the verification

The app calls `GET /napi/verify/{verificationType}/{msisdn}` ([`VerifyController`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/api/VerifyController.kt)), which returns `{token, deviceRedirectUrl}`.

### SMV (`smv`)
[`SilentMobileVerificationService`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/service/smv/SilentMobileVerificationService.kt) sends `POST /mi/verification/1/verify` with `consentGranted: true`, `phoneNumber`, `deviceIp`, `devicePort` and `callbackUrl` set to `{ENTERPRISE_BACKEND_DOMAIN}/napi/verify/callback` (see [the official documentation](https://www.infobip.com/docs/api/connectivity/mobile-identity/silent-mobile-verification)). It sends no `returnUrl`, because the app follows the redirects itself and does not need to land on a page. Infobip responds with one of:
* `REDIRECT` status, with the request token and the device redirect URL
* `ERROR` status, with an error object. The backend returns `400` with `{errorDescription}`, plus the `token` when Infobip returned one.

The Infobip token becomes the token the app polls with.

### CAMARA Number Verification (`nv`)
[`NumberVerifyService`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/service/nv/NumberVerifyService.kt) makes no Infobip call at this step. It generates a random `state` and stores it with the MSISDN. [`VerifyUrlBuilder`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/service/VerifyUrlBuilder.kt) then builds the device redirect URL to `GET /camara/number-verification/v0/authorize` with `state`, `client_id` (`CAMARA_CLIENT_ID`), `redirect_url` (`{ENTERPRISE_BACKEND_DOMAIN}/napi/verify/camara-authorize-complete`) and `login_hint=tel:+{msisdn}`. The `state` is returned as the token.

## Receive the result

### SMV callback
After the device finishes the redirects with the network operator and Infobip, Infobip sends the result to `POST /napi/verify/callback` (see [the official documentation of the verify result](https://www.infobip.com/docs/api/connectivity/mobile-identity/receive-silent-mobile-verification-result)):

| Key         | Type | Required | Description |
|-------------| --- | --- | --- |
| `result`     | enum | No | Request/verification result, either "VALID", "INVALID" or "ERROR" |
| `token` | string | Yes | Unique request identifier. |
| `error`     | Error object | No | Information about occurred error. If there is no error this object is omitted. |

Error object JSON body structure defined as:

| Key         | Type | Required | Description |
|-------------| --- | --- | --- |
| `id`     | integer | Yes | Identifier of the error code (see [the official documentation of Infobip error codes](https://www.infobip.com/docs/essentials/response-status-and-error-codes/#error-codes)). |
| `name` | string | Yes | Error code name (see [the official documentation of Infobip error codes](https://www.infobip.com/docs/essentials/response-status-and-error-codes/#error-codes)). |
| `description`     | string | Yes | Information about occurred error. |

Callbacks for tokens the backend did not issue are ignored.

### CAMARA authorization complete
The device redirect chain ends on `GET /napi/verify/camara-authorize-complete?state=...&code=...`. The backend consumes the `state` and calls `POST /camara/number-verification/v0/verify` with the authorization `code` in the `X-Correlator` header and `{phoneNumber}` in the body. It maps `devicePhoneNumberVerified` to `VALID` or `INVALID`, and an Infobip error to `ERROR`, then returns `204`. If the redirect carries `error` instead of `code`, the result is stored as an error and the endpoint returns `422`. Each `state` can be used once, and it expires after `verify.authorization-state-ttl` (default 5 minutes).

## Provide a polling endpoint to the mobile app

Results are kept in memory by [`VerificationResultStore`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/service/store/VerificationResultStore.kt) for `verify.result-ttl` (default 5 minutes). `GET /napi/verify/result/{token}` returns `204` while the result is pending, or when the token is unknown or expired. Once the result is available it returns `200` with `{token, result, errorDescription}`, and repeated reads return the same result until it expires.

Because the state is in memory, the backend must run as a single instance: the start request, the callback or redirect, and the polling all have to reach the same instance. A production implementation would use a shared store instead.

## SIM-based Number Verification

The SIM-based flows answer synchronously, so they need no callback, state store or polling. [`SimBasedController`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/api/SimBasedController.kt) exposes two steps for each use case:

| Use case | Credential request | Verification |
| --- | --- | --- |
| Verify phone number | `POST /napi/sim-based/verify/dcql` | `POST /napi/sim-based/verify` |
| Get phone number | `POST /napi/sim-based/device-phone-number/dcql` | `POST /napi/sim-based/device-phone-number` |

For the credential request, [`SimBasedService`](https://github.com/infobip/network-apis/blob/master/number-verification/backend/infobip-napi-enterprise-backend/src/main/kotlin/com/infobip/napi/service/simbased/SimBasedService.kt):
1. generates a random `nonce`
2. sends the app's `carrierIds` and the nonce to `POST /camara/number-verification/v2/dcql/verify` (or `/v2/dcql/device-phone-number`)
3. picks the first carrier, in the order the app sent them, for which Infobip returned a `credential_authorization_jwt`. If there is none, it returns `400` with `No supported carrier: ...`
4. wraps that DCQL credential in an OpenID4VP request (`protocol: openid4vp-v1-unsigned`, `response_type: vp_token`, `response_mode: dc_api`, the nonce and `dcql_query`) and returns `{nonce, carrierId, credentialRequest}`, with the request serialized as a JSON string

For the verification, the backend passes the app's `vpToken` to Infobip in the `X-Correlator` header:
* verify phone number: `POST /camara/number-verification/v2/verify` with `{phoneNumber}`, returned to the app as `{verified}`
* get phone number: `GET /camara/number-verification/v2/device-phone-number`, returned to the app as `{phoneNumber}`

Invalid bodies and Infobip API rejections return `400` with `{errorDescription}`. For the request and response formats, see the [SIM-based Number Verification developer guide](https://github.com/infobip/network-apis/blob/master/number-verification-2.0/docs/Developer_guide_for_NV2_Infobip.md).
