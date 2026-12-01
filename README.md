# Terminal Livre ARM64 package mirror

This public repository hosts the dedicated APT feed for the ARM64 app `com.luiz.terminalivre`. It is separate from the private Android app source repository and contains only packages rebuilt for the app's custom prefix.

APT base URL: `https://raw.githubusercontent.com/contactonarutoealadim23-sketch/Terminal---Livre---Packages/main/apt/termux-main`

The feed is not ready for installation until the signed `dists/stable/Release` index and matching `.deb` packages have been published and the matching APK has been validated. The initial feed will contain only the packages built into the ARM64 bootstrap, not the complete Termux catalog. Do not add this feed to the original Termux app.

Repository signing public key: [`mirror-signing-key.asc`](mirror-signing-key.asc)
