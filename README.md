# Authenticity Scanner iOS Model Packs

This repository hosts downloadable Core ML model packs for Authenticity Scanner iOS.

Current stable release:

```text
ios-model-packs-2026-04-25
```

Stable release:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/tag/ios-model-packs-2026-04-25
```

Experimental release:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/tag/ios-model-packs-2026-04-26-experimental
```

## Manifest URLs

Corvi still-image pack:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/download/ios-model-packs-2026-04-25/corvi-clip-coreml-v1-github-manifest.json
```

D3/XCLIP video temporal pack:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/download/ios-model-packs-2026-04-25/d3-xclip-coreml-v1-github-manifest.json
```

Optional ReStraV pack:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/download/ios-model-packs-2026-04-25/restrav-coreml-v1-github-manifest.json
```

Experimental TikTok ReStraV pack:

```text
https://github.com/sabaaziz991-hash/authenticity-scanner-ios-models/releases/download/ios-model-packs-2026-04-26-experimental/restrav-tiktok-social-experimental-v1-github-manifest.json
```

The iOS app downloads files listed in these manifests and verifies their SHA-256 checksums before installation.

## Included Packs

- `clipdet-latent10k-plus-coreml-v1`, version `0.1.0`: downloadable official CLIPDET Latent10K+ still-image LLR head.
- `clip-ojha-coreml-v1`, version `1.0.1`: downloadable CLIP/Ojha reference pack for still-image and shared video-frame evidence.
- `corvi-clip-coreml-v1`, version `0.1.0`: downloadable Corvi-compatible MobileCLIP-S0 still-image head. This is not the original Corvi2023 ResNet detector; it is a compact CLIP-linear route over MobileCLIP-S0 embeddings and is marked `external-validation-warning`.
- `d3-xclip-coreml-v1`, version `0.4.0`: downloadable local video temporal evidence. This pack is conservatively calibrated on the current user-labeled TikTok fixture set and still needs larger held-out validation.
- `restrav-coreml-v1`, version `0.1.0`: optional experimental ReStraV branch. This pack is not production-calibrated and should remain user-unlocked/off by default.
- `restrav-tiktok-social-experimental-v1`, version `0.1.0`: candidate-only TikTok ReStraV head for manual review. It is hosted separately, marked `experimental-candidate-only`, and should not be treated as production verdict evidence.

The main MobileCLIP-S0 still-image pack is bundled inside the iOS app and is not hosted here.
