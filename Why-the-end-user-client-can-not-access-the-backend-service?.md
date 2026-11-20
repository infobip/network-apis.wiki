The mobile app reaches the backend through the URL compiled into it with the Gradle property `backendDomain` (see the [mobile application README](https://github.com/infobip/network-apis/blob/master/number-verification/mobile-application/README.md#backend-domain)). The default is `http://localhost:8080`, which a device or emulator cannot use to reach a backend running on your machine.

Rebuild the app with a `backendDomain` the device can reach:
* the publicly exposed backend URL, for example `-PbackendDomain=https://enterprise-backend.example.com`
* Android emulator on the same machine as the backend: `-PbackendDomain=http://10.0.2.2:8080`
* physical device on the same Wi-Fi network as the backend: the backend machine's IP address assigned by the router, for example `-PbackendDomain=https://192.168.1.10:8443`

Keep in mind:
* Android debug builds allow cleartext HTTP only to `localhost` and `10.0.2.2`. Release builds and iOS require HTTPS.
* `backendDomain` must be the same URL as the backend's `ENTERPRISE_BACKEND_DOMAIN`. The app uses it to recognise the end of the device redirect chain.
* During SMV and CAMARA Number Verification the app sends the verify request and follows the redirects over mobile data. A backend that is reachable only on the local network cannot be reached at that point. Use a publicly exposed backend for those flows.
