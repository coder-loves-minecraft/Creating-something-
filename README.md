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

## Run the cloud build from your phone

The repository includes a manual GitHub Actions workflow so the Rust/WebAssembly compile happens on a GitHub-hosted runner, not on the Redmi.

1. Open the repository's **Actions** tab.
2. Choose **Build Horizon Web**.
3. Tap **Run workflow** and keep the upstream ref as `web`.
4. When the run finishes, open its **Artifacts** section and download `horizon-web-build-<run number>`.

The workflow checks out the public `Yeet-Masta/horizon-web` repository at the selected ref, installs the Rust/WebAssembly toolchain pinned by its `Cargo.lock`, runs the browser-hazard check, builds the threaded `wasm32` client with `web/build.sh --fast`, and runs the upstream Playwright smoke test. The smoke test verifies that the WebAssembly module loads and the isolated worker can make a same-origin request.

**The artifact contains only the browser application files. It does not contain Minecraft resources, a Minecraft JAR, or account credentials.** The smoke test without a private resources pack does not launch a playable single-player world.

## Hosting requirements

- Serve the build over HTTPS (or localhost) so Chrome can use WebGPU and service workers.
- Keep `index.html`, `coi.js`, `worker.js`, the `pkg/` output, and `fonts/` together.
- Horizon Web includes `coi.js`, a service-worker fallback that supplies COOP/COEP headers on static hosts that cannot set response headers themselves. The browser may need to reload once after the service worker takes control.
- The upstream README documents the build and host requirements: https://github.com/Yeet-Masta/horizon-web/blob/web/web/README.md

## Licensing

The upstream repository's README and GitHub license metadata should be checked together before redistribution or publishing modified binaries. Preserve upstream notices and comply with the license actually governing the checked-out revision. This project does not include Minecraft assets and is not affiliated with Mojang or Microsoft.

## Current status

- [x] Project workspace created.
- [x] Upstream browser port identified.
- [x] WebGPU detected by Chrome on the phone.
- [x] Add a manual GitHub Actions build workflow.
- [ ] Run the cloud build and inspect its artifact.
- [ ] Deploy the build over HTTPS and verify COOP/COEP on the hosted page.
- [ ] Prepare the user's own Minecraft Java 26.3 resources locally; never upload them publicly.
- [ ] Confirm an actual single-player world starts in Android Chrome.
- [ ] Test controls and add mobile touch input support if needed.
- [ ] Profile performance on the Redmi.
