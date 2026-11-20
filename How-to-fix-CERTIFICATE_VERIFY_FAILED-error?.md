`CERTIFICATE_VERIFY_FAILED` came from the earlier Flutter client. In the current Kotlin Multiplatform app, the same problem appears as a TLS handshake error: `SSLHandshakeException: Trust anchor for certification path not found` on Android, or an `NSURLErrorDomain` server trust failure on iOS. It means the backend presents a certificate that the device does not trust, such as a self-signed certificate or one issued by a private CA.

The proper fix is to serve the backend with a certificate from a publicly trusted CA. Release builds and iOS require valid HTTPS.

For local development only:
* **Android**: debug builds use `androidApp/src/debug/res/xml/network_security_config.xml`. To trust your development CA in debug builds only, add it there as a trust anchor (`<trust-anchors>` with a `<certificates src="@raw/your_ca"/>` entry). Alternatively, use plain HTTP to `10.0.2.2` or `localhost`, which debug builds already allow.
* **iOS**: install your development CA profile on the device or simulator and enable full trust for it under *Settings > General > About > Certificate Trust Settings*.

Do not disable certificate validation in the app. That removes TLS protection for every connection, including the calls carrying authorization credentials.
