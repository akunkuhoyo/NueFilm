# NueFilm

NueFilm is a React Native and Expo media application adapted from Valora Film. The project contains an Android-first application, native playback components, and support for external provider extensions.

## Getting started

Use a recent supported Node.js version, Android Studio and the Android SDK. Install dependencies with `npm ci`, then run `npm run android`. A native development build is required; Expo Go is not sufficient. The Android application ID is `com.nuevagroup.nuefilm`.

The TMDB API key is configured by the user in the app settings. TMDB-powered search and metadata features are unavailable until a key is provided. A mobile app cannot keep an API key fully secret from a determined device owner; use a server-side proxy for private service credentials. Do not commit API keys, signing keys, Firebase configuration, or environment files.

Film listings and playback rely on external providers and licensed media sources. Provider availability, links, codecs, and regional access can change independently of this project. Only use content you have permission to access.

## Security and releases

The updater checks NueFilm GitHub releases. No APK release is included; configure and review your own signed release process before distribution. Provider extensions execute third-party code in a sandbox and still carry risk; only install providers you trust. Android backup is disabled to reduce exposure of local data. The app includes a local HTTP service for torrent playback and inherits compatibility requirements for some HTTP providers. Review networking, dependencies, and extension isolation before production deployment.

## Attribution and license

Based on Valora Film by the Valora Film Team and contributors. See [LICENSE](LICENSE) for the original Apache 2.0 license. The original provider integration references are retained where needed for compatibility. This repository is an independent adaptation. Existing launcher graphics may still contain previous branding.
