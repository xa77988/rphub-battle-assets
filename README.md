# rphub-battle-assets

Public static asset repository for the RP-Hub battle panel demo.

## Expected Pages URLs

Once GitHub Pages is enabled from the `main` branch, assets are served at:

```text
https://xa77988.github.io/rphub-battle-assets/assets/web/<asset-name>.svg
```

The repository root should contain:

```text
assets/web/*.svg
```

## Asset format note

The current GitHub text-write connector cannot commit native JPEG/PNG binary blobs. The committed SVG files wrap optimized local JPEG data as inline `data:image/jpeg;base64` content so they can be served as static text-compatible assets. After Git/CLI authentication, the native optimized JPEG sources can be committed directly under `assets/web-src/`.

## Pages setup

Repository Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)`.

Until Pages is enabled, demo panels should retain a temporary CDN fallback for missing assets. Those fallback links are session-scoped and must not be treated as production hosting.
