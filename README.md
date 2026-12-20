# DOSAYGO Apps (Umbrel Community App Store)

This repository is an Umbrel Community App Store (`id: dosaygo`, `name: DOSAYGO Apps`) packaging **BrowserBox (BYOL)**, self-hosted remote browser isolation pinned to `ghcr.io/browserbox/browserbox:21.1.9@sha256:8289b0fd747e4108b55c324d6d6c0d35a1743a83926688e4f2040ad7a11dac92` (`linux/amd64` and `linux/arm64`).

## License key required

**Installed on umbrelOS and need a key?** [**Get your product key**](https://browserbox.io/go/gh-umbrel-readme-key?to=truenas). The container checks `LICENSE_KEY` on boot and exits without a valid key.

Commercial licenses are $149/seat/year (one seat = one concurrent session). To evaluate BrowserBox first on `browserbox.io/evaluate`:

- **Free 14-day organization evaluation:** apply with a work email on a validated organization domain (reviewed, up to 2 concurrent sessions, no payment details).
- **$5 14-day instant company-domain evaluation:** 2 concurrent sessions for eligible company domains, with a single-use $5 promo code toward a commercial license.
- **$29/seat 7-day paid evaluation:** works with any email address; refunded after a commercial license payment clears (otherwise all sales are final).

## Add this store to umbrelOS

1. Open the **App Store** in umbrelOS.
2. Open the `...` menu in the top-right corner and select **Community App Stores**.
3. Paste `https://github.com/BrowserBox/umbrel-app-store` and select **Add**.
4. Open **DOSAYGO Apps** and select **BrowserBox (BYOL)**.

## Configuration and known limits

- **Settings:** After installing, open the app's settings in umbrelOS, fill in both fields together, and save. `LICENSE_KEY` is your BrowserBox license key. `LOGIN_TOKEN` is 32 to 128 characters from `0-9` and `a-f`; keep it private, because it is your password. Your key stays on your own Umbrel.
- **Open it:** Go to `https://umbrel.local:8888/login?token=` followed by your `LOGIN_TOKEN`. Use your own device name if it is not `umbrel.local`. You do not need to edit `docker-compose.yml`.
- **HTTPS:** umbrelOS 2.0 serves the app over HTTPS, so you do not need your own reverse proxy. Use `https`, not `http`: BrowserBox does not show a page over plain HTTP. Your browser may warn about umbrelOS's own certificate the first time.
- **Testing status:** On 17 December 2026, on umbrelOS (amd64) in a virtual machine, an app installed clean from this repository at version 21.1.5 showed a web page in BrowserBox over HTTPS, and showed one again after a restart through Umbrel. An existing install updated from 21.1.2-patch.1 to 21.1.5 kept its settings and showed a page. Not tested: version 21.1.9 on a live umbrelOS host (updated from 21.1.5 before the 2026-12-25 07:52:13 UTC cutoff for versions below 21.1.9; YAML and Compose config validated only), arm64 devices, audio, document viewing and DevTools.

## Store license

The MIT license in `LICENSE` applies only to the Umbrel store manifest and compose files in this repository. BrowserBox itself is commercial software and is licensed separately.
