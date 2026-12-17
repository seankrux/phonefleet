# PhoneFleet

PhoneFleet is a Windows-friendly control plane for running multiple isolated Android phones on one workstation. It is a downstream of the GPLv3 [Enmulator](https://github.com/engnzdl/enmulator) project, focused on multi-device operation, per-phone account organization, manual control, and agent automation.

## What it provides

- **Multiple isolated phones** — create, clone, start, stop, snapshot, back up, and delete Android Virtual Devices (AVDs).
- **Different phone profiles** — select hardware profiles with different Android versions, models, resolutions, and DPI.
- **Live phone control** — view each phone, tap, swipe, type, press Android keys, inspect logs, transfer files, and capture screenshots/recordings.
- **Account mapping** — assign an account label and notes to each phone profile from **Manage** or through the API. PhoneFleet stores labels only, not credentials.
- **Agent API** — a token-protected localhost REST API for device lifecycle, structured input, screenshots, logcat, preferences, snapshots, and raw ADB commands.
- **Windows builds** — Tauri 2 produces an MSI installer; GitHub Actions builds Windows, Linux, and macOS artifacts on free hosted runners for this public repository.

## Windows quick start

1. Install the latest `PhoneFleet_x64_en-US.msi` from Releases.
2. Open PhoneFleet and set **Settings → SDK Path** to an Android SDK containing `cmdline-tools`, `platform-tools`, and `emulator`.
3. Use **Workspace** to install or repair missing SDK components and download a system image.
4. Choose **New device**, select a phone profile and Android image, then create the device.
5. Start the phone. Use **Display** for interactive control, **Manage** to assign an account label, and **Workspace → REST API → Start API** for agents.

For source builds on Windows, install Node.js 22+, Rust, Java, and the Microsoft C++ build tools, then run:

```powershell
npm ci
npm run tauri build
```

## Agent API

The API binds only to `127.0.0.1` and requires the `x-api-token` header. The token is generated locally in `config.json` under `api_token`; do not commit or share it.

```powershell
# List phones
curl.exe -H "x-api-token: $env:PHONEFLEET_TOKEN" http://127.0.0.1:8080/api/devices

# Assign an account label and notes to a phone
curl.exe -H "x-api-token: $env:PHONEFLEET_TOKEN" `
  -H "Content-Type: application/json" `
  -X PATCH http://127.0.0.1:8080/api/devices/atlas_vm/preferences `
  -d '{"account":"gmail-01","account_notes":"Bitwarden item: Gmail 01"}'

# Open a URL, tap, type, swipe, or press a key
curl.exe -H "x-api-token: $env:PHONEFLEET_TOKEN" `
  -H "Content-Type: application/json" `
  -X POST http://127.0.0.1:8080/api/devices/atlas_vm/input `
  -d '{"action":"open_url","url":"https://example.com"}'

curl.exe -H "x-api-token: $env:PHONEFLEET_TOKEN" `
  -H "Content-Type: application/json" `
  -X POST http://127.0.0.1:8080/api/devices/atlas_vm/input `
  -d '{"action":"tap","x":720,"y":980}'

# Screenshot
curl.exe -H "x-api-token: $env:PHONEFLEET_TOKEN" `
  http://127.0.0.1:8080/api/devices/atlas_vm/screenshot -o atlas.png
```

The full contract is served at `/api/openapi.json` and checked into `openapi.json`. `PUT` preferences replaces the whole object; `PATCH` merges top-level keys. A raw `POST /devices/{id}/adb` endpoint remains available for operations not covered by structured actions.

For cloud-hosted agents, keep the API private and reach it through an authenticated private network or tunnel such as Tailscale. Do not expose ADB or the PhoneFleet API directly to the public internet.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | React desktop UI |
| `src-tauri/` | Rust/Tauri backend, AVD lifecycle, ADB bridge, REST API |
| `profiles/` | Bundled phone profile definitions |
| `openapi.json` | REST API contract |
| `.github/workflows/build.yml` | Multi-platform CI and release packaging |

## Development

```bash
npm ci
npm run build
cd src-tauri
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

Run the desktop app locally:

```bash
npm run tauri dev
```

On Linux, Tauri also needs the WebKitGTK/GTK development packages listed in `.github/workflows/build.yml`.

## Scope and licensing

PhoneFleet is distributed under GPLv3 because it is derived from Enmulator. The upstream copyright and license notices are retained in `LICENSE`.

Use PhoneFleet only for devices, accounts, applications, and services you own or are authorized to test. Account labels are organizational metadata; PhoneFleet does not store passwords or automate third-party account creation.
