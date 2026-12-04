# Horizon Web on Redmi

This repository is the project workspace for testing Horizon Web on an Android phone (Redmi Note 15 Pro 5G, Chrome).

## Upstream project

- Browser port: https://github.com/Yeet-Masta/horizon-web (branch: `web`)
- Upstream Horizon: https://github.com/horizon-rust/horizon
- Browser build documentation: https://github.com/Yeet-Masta/horizon-web/blob/web/web/README.md

Horizon Web describes itself as Minecraft: Java Edition 26.3 compiled to WebAssembly and rendered with WebGPU. It requires the player to prepare resources from their own legitimate Minecraft Java Edition 26.3 installation. **Never commit or publicly host Minecraft resource files, jars, account tokens, or other proprietary game assets.**

## Phone-first goal

Run the upstream browser build in Chrome on Android, then verify and improve:

1. WebGPU device creation and rendering on Android.
2. Cross-origin isolation (COOP/COEP) and SharedArrayBuffer for the threaded build.
3. A single-thread fallback only if the upstream project's documented limitations allow the required single-player mode.
4. Touchscreen movement, camera look, jump, break/place, inventory and menus.
5. Memory use, thermal behavior, frame pacing and world-loading performance on the Redmi Note 15 Pro 5G.

## Important constraints

- WebGPU being present does not prove the complete game works on this phone.
- The default threaded build needs cross-origin isolation. The upstream project documents a `--no-threads` build, but also notes that its single-thread build cannot currently host single-player.
- A secure HTTPS host is needed for WebGPU outside localhost. COOP/COEP headers must be configured by the host; the upstream project also includes `web/coi.js`.
- The upstream web README currently documents desktop Chrome/Edge versions, not Android touch support. Mobile compatibility must be tested rather than assumed.
- Use a cloud build runner (for example GitHub Actions/Codespaces) from the phone; compiling the full Rust/WebAssembly project on the phone itself is not the initial plan.

## Licensing

The upstream repository's README and GitHub license metadata should be checked together before redistribution or publishing modified binaries. Preserve upstream notices and comply with the license actually governing the checked-out revision. This project does not include Minecraft assets and is not affiliated with Mojang or Microsoft.

## Current status

- [x] Project workspace created.
- [x] Upstream browser port identified.
- [x] WebGPU detected by Chrome on the phone.
- [ ] Confirm a real Android browser build starts.
- [ ] Verify COOP/COEP on our deployment.
- [ ] Test controls and add mobile input support.
- [ ] Profile performance on the Redmi.
