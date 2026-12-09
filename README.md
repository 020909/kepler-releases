# Kepler releases

Downloads for Kepler, the app by Kyros Labs that tests robot models fairly, catches the bad episodes and proves what changed.

Each release holds the Apple Silicon and Intel dmg for macOS 13 or newer and, from 0.9.0-beta.2, a Linux AppImage and .deb for x64 (Ubuntu 22.04 or newer), each with a `.sha256` file. Check what arrived with:

```
shasum -a 256 Kepler-arm64.dmg
sha256sum Kepler-0.9.0-beta.3-amd64.deb
```

The builds are unsigned betas and run simulation only. See https://kyroslabs.tech/download for install steps and https://kyroslabs.tech/changelog for what changed.

Found a bug? Open an issue here. Feedback: https://kyroslabs.tech/contact?topic=Beta

The source code is not in this repository.
