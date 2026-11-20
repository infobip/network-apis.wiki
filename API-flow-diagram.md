The diagrams show the generic integration flow between a mobile device, an enterprise backend, Infobip and the mobile network operator (MNO). The notes under each diagram list where this demo differs from it.

In all flows of this demo:
* The backend authenticates to Infobip with the static `Authorization` header from `INFOBIP_AUTHORIZATION_HEADER_VALUE` (for example an API key), so there is no step that generates an Infobip access token.
* The app authenticates to the backend under `/napi` (see [Handling verify request on enterprise backend](Handling-verify-request-on-enterprise-backend)).

## Silent Mobile Verification

<center><img src="images/smvSequenceDiagram.svg" alt="Silent Mobile Verification flow"></center>

How the demo differs:
* The app starts the verification with `GET /napi/verify/smv/{msisdn}`, over the cellular network.
* The verify request to Infobip also carries `deviceIp` and `devicePort`, resolved from the app's request. It sends no `returnUrl`.
* The backend does not answer with a `302`. It returns `{token, deviceRedirectUrl}` as JSON, and the app follows the redirect chain itself. The chain ends at Infobip.
* Infobip sends the result to `{ENTERPRISE_BACKEND_DOMAIN}/napi/verify/callback`. The app gets it by polling `GET /napi/verify/result/{token}`.

## CAMARA Number Verification

<center><img src="images/nvNetworkBasedSequenceDiagram.svg" alt="CAMARA Number Verification flow"></center>

How the demo differs:
* The app starts the verification with `GET /napi/verify/nv/{msisdn}`. The backend makes no Infobip call at this step. It returns `{token, deviceRedirectUrl}`, where the token is the generated `state` and the redirect URL points to `GET /camara/number-verification/v0/authorize` with `state`, `client_id` (`CAMARA_CLIENT_ID`), `redirect_url` and `login_hint=tel:+{msisdn}`. The app follows the redirect chain itself, over the cellular network.
* The chain ends on the backend's `redirect_url`, `/napi/verify/camara-authorize-complete`.
* The backend does not exchange the authorization code for an access token. It calls `POST /camara/number-verification/v0/verify` with the code in the `X-Correlator` header and `{phoneNumber}` in the body.
* The backend stores the result as `VALID`, `INVALID` or `ERROR`, and the app gets it by polling `GET /napi/verify/result/{token}`.

## SIM-based Number Verification

<center><img src="images/nvSimBasedSequenceDiagram.svg" alt="SIM-based Number Verification flow"></center>

How the demo differs:
* The app sends only the carrier IDs to `POST /napi/sim-based/verify/dcql`. The backend picks the first carrier that Infobip supports and returns `{nonce, carrierId, credentialRequest}`, where `credentialRequest` is the OpenID4VP request as a JSON string, wrapped in `{"requests": [...]}` as `GetDigitalCredentialOption` expects it.
* The app sends `{phoneNumber, vpToken}` to `POST /napi/sim-based/verify` and gets `{verified}` back in the same response. There is no polling.

The get phone number flow works the same way, with `POST /napi/sim-based/device-phone-number/dcql` and `POST /napi/sim-based/device-phone-number`. For its sequence diagram, see the [SIM-based Number Verification developer guide](https://github.com/infobip/network-apis/blob/master/number-verification-2.0/docs/Developer_guide_for_NV2_Infobip.md).