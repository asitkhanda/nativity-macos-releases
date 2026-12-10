# Nativity for Mac, releases

Notarized DMGs of [Nativity](https://speaknativity.com) for the Mac: voice typing in English and 22 Indian languages, in any app, entirely on your Mac. Requires macOS 15 or later on Apple Silicon.

The source code is open: [asitkhanda/nativity-macos](https://github.com/asitkhanda/nativity-macos) (Apache-2.0). This repository holds only the downloads, and is where the app's built-in updater looks for new versions.

## Install

With Homebrew:

```bash
brew tap asitkhanda/nativity-tap
brew install --cask nativity
```

Or download the [latest DMG](https://github.com/asitkhanda/nativity-macos-releases/releases/latest/download/Nativity.dmg), open it and drag Nativity to Applications. All versions are on the [Releases](https://github.com/asitkhanda/nativity-macos-releases/releases) page.

## Verify a download

Every DMG is signed with a Developer ID certificate and notarized by Apple. The Homebrew cask pins each DMG's SHA-256, and you can check one yourself:

```bash
shasum -a 256 Nativity-1.8.0.dmg
spctl --assess --type open --context context:primary-signature -v Nativity-1.8.0.dmg
```

In-app updates are additionally signed with a Sparkle EdDSA key; the app refuses any update or feed that does not verify.

## About the `deps-2026-11` release

This pre-release is not an app version. It hosts prebuilt dependencies (ONNX Runtime, ONNX Runtime Extensions, CTranscribe) that the source repository downloads when you build Nativity from source.

## Issues and security

Report bugs and requests in the [source repository](https://github.com/asitkhanda/nativity-macos/issues). To report a security problem privately, email dev@refrakted.com.

## License

The app is licensed under Apache-2.0; see the [source repository](https://github.com/asitkhanda/nativity-macos). The Nativity name and icon are not covered by the license.
