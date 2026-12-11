# DOSAYGO Apps (Umbrel Community App Store)

**Installed on umbrelOS and need a key?** [**Get your product key**](https://browserbox.io/go/gh-umbrel-readme-key?to=truenas). The container checks `LICENSE_KEY` on boot and exits without one. Commercial is $119/seat/year. To try it first: $20/seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain.

This repository is an Umbrel Community App Store (`id: dosaygo`, `name: DOSAYGO Apps`) packaging **BrowserBox (BYOL)**, self-hosted remote browser isolation pinned to `ghcr.io/browserbox/browserbox:21.1.2@sha256:b115f1dee7a9b3339f097deddafa562f801c8fc336df0c467aab0db7bab0f337` (`linux/amd64` and `linux/arm64`).

## License key required

## Add this store to umbrelOS

1. Open the **App Store** in umbrelOS.
2. Open the `...` menu in the top-right corner and select **Community App Stores**.
3. Paste `https://github.com/BrowserBox/umbrel-app-store` and select **Add**.
4. Open **DOSAYGO Apps** and select **BrowserBox (BYOL)**.

## Configuration and known limits

- **License file:** Create `${APP_DATA_DIR}/license.env` containing `LICENSE_KEY=your-license-key` before starting the app. Do not hardcode your key inside `docker-compose.yml`.
- **Hostname:** Set `BBX_HOSTNAME` in `dosaygo-browserbox/docker-compose.yml` to a hostname you control.
- **HTTPS reverse proxy:** The compose manifest sets `BBX_TLS_MODE=external` and exposes ports `8886-8889` (`8888` via `app_proxy`). Terminate TLS for ports `8886-8889` on your reverse proxy.
- **Testing status:** YAML manifests, `docker compose config -q`, and the multi-arch OCI manifest digest (`linux/amd64`, `linux/arm64`) have been verified. Live installation on an umbrelOS host has not yet been tested.

## Store license

The MIT license in `LICENSE` applies only to the Umbrel store manifest and compose files in this repository. BrowserBox itself is commercial software and is licensed separately.
