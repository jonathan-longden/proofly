# PROOFLY 0.2 — installable PWA prototype

## Publish
Upload all four application files (`index.html`, `manifest.webmanifest`, `service-worker.js`, `icon.svg`) to the same folder on a static HTTPS host.

## Install on Android
1. Open the published HTTPS address in Chrome.
2. Open Chrome's three-dot menu.
3. Choose **Install app** or **Add to Home screen**.
4. Launch PROOFLY from the home screen.

## Install on iPhone
1. Open the published HTTPS address in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.

## Prototype scope
Local-first proof sessions, photo/video file input, IndexedDB storage, SHA-256 file fingerprints, hash-linked event log, JSON export and integrity verification.

## Limitations
The app stores data in this browser/device. Browser storage may be cleared; export backups. Device-reported time and GPS are not independently authenticated. Hashes prove file consistency against a recorded hash, not scene authenticity. The event chain is not anchored to a trusted external timestamp or remote immutable service. This is not a certified evidence or legal-admissibility service.

No paid API, backend or AI service is included.
