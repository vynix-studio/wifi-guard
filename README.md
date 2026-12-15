# WiFiGuard

WiFiGuard is a local Wi-Fi monitoring application that scans nearby access points, scores them for signs of rogue access points and Evil Twin attacks, and presents the results in a live dashboard. It combines a Python/Flask service, a React/TypeScript interface, SQLite persistence, and an optional Electron desktop shell.

The application is intended for local defensive monitoring. Its findings are rule-based indicators, not proof that an access point is malicious. Verify suspicious results with your network administrator and other trusted sources.

## Contents

- [Architecture](#architecture)
- [Requirements](#requirements)
- [Run from source](#run-from-source)
- [Configuration](#configuration)
- [How scanning and detection work](#how-scanning-and-detection-work)
- [Dashboard features](#dashboard-features)
- [HTTP API and live updates](#http-api-and-live-updates)
- [Data storage](#data-storage)
- [Desktop application and installers](#desktop-application-and-installers)
- [Troubleshooting](#troubleshooting)
- [Repository map](#repository-map)

## Architecture

```text
Windows netsh / Linux nmcli
            │
            ▼
 Python scanner → detection engine → SQLite
            │                         │
            ├──── Flask JSON API ──────┤
            └──── Socket.IO updates ───┘
                         │
                         ▼
              React + TypeScript UI
          (Vite in development; Flask
           serves built assets in use)
                         │
              Optional Electron shell
```

The backend owns scanning, verdicts, settings, trusted APs, and the alert log. The browser UI fetches initial data over HTTP and receives subsequent scan states over Socket.IO. In a packaged desktop build, Electron starts the backend executable and opens its local web UI.

## Requirements

- Python 3.11 or later and [uv](https://docs.astral.sh/uv/) for backend development.
- Node.js and pnpm for the frontend. Electron packaging uses npm in `electron/`.
- Windows with the native WLAN service and `netsh`, or Linux with NetworkManager and `nmcli` available on `PATH`.
- A Wi-Fi adapter and operating-system permissions/driver support that allow nearby network scans.

Scanning is implemented for Windows and Linux. Other operating systems can run the interface and API, but the scanner dispatch raises `NotImplementedError` for unsupported platforms.

## Run from source

Start the backend in one terminal:

```bash
cd backend
uv sync
uv run python app.py
```

Start the frontend in a second terminal from the repository root:

```bash
pnpm install
pnpm dev
```

Open `http://localhost:5173`. The backend listens on `http://127.0.0.1:5000`; Vite's browser UI connects to it. The backend also serves the production frontend build on port 5000 after `pnpm build` creates the root `dist/` directory. If no built frontend exists, the API still runs and `/` explains how to start the UI.

Useful root scripts:

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start Vite development server on port 5173 (opens a browser). |
| `pnpm build` | TypeScript/Vite production build into `dist/`. |
| `pnpm preview` | Preview the built frontend with Vite. |
| `pnpm lint` | Run ESLint over `src/`. |

To run the desktop shell from source, build the frontend, install Electron dependencies, and launch Electron. It starts the backend with Python from `PATH` (or the executable named by `WIFIGUARD_PYTHON`) and loads the local service:

```bash
pnpm install
pnpm build
cd electron
npm install
npm start
```

The shell sets `WIFIGUARD_DEV=1` by default for source runs. This enables Flask debug mode; keep the service bound to the local machine and do not enable this mode in a packaged build.

## Configuration

### Frontend connection

The frontend uses `http://localhost:5000` by default. Set `VITE_API_BASE_URL` at Vite build/dev time to use another backend URL, for example:

```bash
VITE_API_BASE_URL=http://127.0.0.1:5001 pnpm dev
```

Vite exposes this variable to the frontend bundle, so configure it before building if the deployed backend URL differs. The backend enables CORS to support a separate Vite development server.

### Runtime settings

Settings are stored in SQLite and can be changed in the Settings page or through `POST /api/settings`:

| Key | Default | Meaning |
| --- | ---: | --- |
| `scan_interval` | `10` | Delay in seconds between scan cycles. Windows may spend about two additional seconds waiting for an on-demand scan to settle. |
| `suspicious_threshold` | `20` | Scores at or above this value are `Suspicious`. |
| `alert_threshold` | `50` | Scores at or above this value are `Rogue`. |

Values are persisted as strings. The backend converts thresholds and the interval to integers when using them. Settings updates accept recognized keys; unrecognized keys are ignored.

The scan control can pause/resume the monitor independently of the interval. Flask binds to `127.0.0.1:5000`, not a public interface. `WIFIGUARD_DEV=1` enables the Flask/Werkzeug debugger for local development only.

## How scanning and detection work

### Scanning

`backend/wifiguard/scanner/` selects a native scanner based on the operating system:

- **Windows:** requests a scan through the Native Wi-Fi API (`WlanScan`) using Python `ctypes`, waits briefly for results, then reads and parses `netsh wlan show networks mode=bssid`. Output is flattened to one record per BSSID.
- **Linux:** runs `nmcli -t -f SSID,BSSID,SIGNAL,CHAN,SECURITY device wifi list --rescan yes` and parses escaped terse fields. Hidden SSIDs are represented as `(hidden)`; the combined security label is used for both authentication and encryption fields.

Both scanners return records with `ssid`, `bssid`, `signal` (0–100 percent), `channel`, `authentication`, and `encryption`. The scanner does not connect to networks or capture traffic.

### Rule-based scoring

`backend/wifiguard/detection/engine.py` groups observations by SSID and scores each BSSID against the trusted entry for that SSID. Default point weights are:

| Signal | Points | When it applies |
| --- | ---: | --- |
| BSSID mismatch | 50 | The SSID has a trusted BSSID and this entry uses another BSSID. |
| Vendor OUI mismatch | 15 | The first three MAC address octets differ from the reference BSSID. |
| Channel mismatch | 10 | The channel differs from the reference entry in the current scan. |
| Signal anomaly | 10 | This is the strongest entry and its signal is at least 15 percentage points stronger than the reference. |
| Encryption downgrade | 25 | Its encryption rank is weaker than the reference entry in the current scan. |
| Baseline channel drift | 15 | A trusted BSSID's channel differs from the channel recorded when it was trusted. |
| Baseline encryption drift | 50 | A trusted BSSID's encryption is weaker than its recorded baseline. |

The score is the sum of fired rules; the backend returns the score as calculated, while the UI caps its displayed risk score at 100. A score below the suspicious threshold is `Safe`; scores from the suspicious threshold up to (but not including) the rogue threshold are `Suspicious`; scores at or above the rogue threshold are `Rogue`.

When no AP is trusted for an SSID, the strongest observed BSSID acts as the within-scan reference. In this case there is no BSSID mismatch rule, but relative OUI, channel, signal, and encryption comparisons can still contribute. The baseline rules apply only to a trusted BSSID and can detect drift even if it is the only BSSID observed for that SSID.

Trusting an AP records its current channel and encryption as a baseline when it is present in the latest scan. If it is not visible, its baseline is initially empty and is filled from a later scan. This means the first observation used as a baseline is assumed legitimate; trust an AP while you know it is in its expected state. Scores are heuristic signals and can produce false positives or miss attacks, especially when adapter data is incomplete or an attacker accurately clones network properties.

The backend retains `first_seen` for each BSSID only for the current process run. The alert log is persistent. It writes an alert when a BSSID's suspicious/rogue verdict or score changes, rather than duplicating the same alert on every scan.

## Dashboard features

The app uses four views selected in `src/App.tsx`:

- **Live Monitor / overview:** scan summary, network table, status and risk indicators, and a network inspector with signal, channel, detection reasons, and recent observations.
- **Alerts:** persistent alert history, clearing the log, and downloading it as CSV.
- **Trusted APs:** list trusted SSID/BSSID pairs; trust and remove access points.
- **Settings:** adjust scan interval and score thresholds, and control scan/notification preferences.

`BackendProvider` in `src/context/BackendContext.tsx` loads the initial scan, trusted list, and settings; holds them in shared React state; and listens for Socket.IO `update` events. It builds a short in-memory observation history when signal or channel changes. Desktop notifications and synthesized sound alerts are browser-side preferences saved in `localStorage`; browser notification permission is also required for desktop notifications. These UI history/preferences are not stored in the backend database.

`src/lib/adapt.ts` translates scanner signal percentage to an approximate dBm value using `percent / 2 - 100`, maps backend verdicts and trust records to UI statuses, and formats relative times. The dBm conversion is an approximation, not a measurement reported directly by the adapter.

## HTTP API and live updates

All API paths are under `/api`. JSON request bodies use `Content-Type: application/json`.

| Method and path | Request | Response / behavior |
| --- | --- | --- |
| `GET /api/health` | — | `{"status":"ok"}` liveness response. |
| `GET /api/networks` | — | Current scan state: `networks`, `last_scan`, `last_scan_at`, and `scanning`. Before the first completed scan, the network list is empty. |
| `GET /api/trusted` | — | Trusted records, including SSID, BSSID, added time, and any stored baseline fields. |
| `POST /api/trusted` | `{"ssid":"…","bssid":"…"}` | Adds/replaces a trusted pair and captures a baseline from the current scan if available. Missing SSID or BSSID returns HTTP 400. |
| `DELETE /api/trusted` | `{"ssid":"…","bssid":"…"}` | Removes that trusted pair. Returns the current trusted list. |
| `GET /api/alerts` | — | Up to 200 newest alert records. |
| `DELETE /api/alerts` | — | Clears the alert log and returns the resulting list. |
| `GET /api/alerts/export` | — | CSV download of up to 10,000 recent alert records. |
| `GET /api/scan` | — | `{"scanning":true|false}`. |
| `POST /api/scan` | `{"scanning":true|false}` | Enables or pauses future monitor cycles and returns the state. |
| `GET /api/settings` | — | Current settings object. |
| `POST /api/settings` | Any subset of `scan_interval`, `alert_threshold`, `suspicious_threshold` | Updates supplied keys and returns all settings. |

The Socket.IO server emits an `update` event after each completed scan and when scan state changes. Its payload has the same shape as `GET /api/networks`. The frontend connects using Socket.IO's WebSocket transport with polling fallback.

## Data storage

SQLite lives at `backend/wifiguard.db` when running from source (next to the `wifiguard` package). The database is created and initialized at backend startup. In a PyInstaller build, the current path calculation remains relative to the bundled `wifiguard` package location. It does not explicitly select an operating-system application-data directory, so do not assume packaged data survives removal of the bundle or its runtime files. It contains:

- `trusted_aps`: SSID/BSSID pairs, added timestamp, and optional channel/encryption baseline columns. Existing databases are migrated to add baseline columns when needed.
- `alert_log`: timestamped verdict, score, and explanatory reasons.
- `settings`: string key/value settings initialized with defaults without overwriting existing values.

Packaged desktop builds place writable application data according to the executable's runtime path; back up the database before removing application data if you need to preserve trust records and alerts.

## Desktop application and installers

The Electron shell in `electron/main.js` starts and supervises the Python backend, waits for its health endpoint, opens a native window, and adds a system tray menu. Closing the window hides it so monitoring continues. The tray menu can stop/start/restart the backend or quit the application. In packaged mode, Electron launches the PyInstaller binary from its resources directory; it does not require a Python installation.

Build installers on the target operating system because PyInstaller and electron-builder produce native artifacts:

1. Build the UI: `pnpm install` then `pnpm run build` from the repository root.
2. Build the backend executable: install the backend and PyInstaller, then run `pyinstaller packaging/wifiguard.spec --distpath packaging/dist --workpath packaging/build --noconfirm`.
3. From `electron/`, run `npm install`, then `npm run dist:linux` or `npm run dist:win` on the matching OS.

Artifacts are written to `packaging/installers/`. Linux targets AppImage and `.deb`; Windows targets an NSIS `.exe` installer. The GitHub Actions workflow at `.github/workflows/build-desktop.yml` can build Linux, Windows, or both when manually dispatched; installers are uploaded as workflow artifacts. See [packaging/README.md](packaging/README.md) for more detail.

## Troubleshooting

- **No networks appear:** verify Wi-Fi is enabled, the adapter/driver supports scanning, and the OS scanner command works (`netsh wlan show networks mode=bssid` on Windows; `nmcli device wifi list --rescan yes` on Linux). On Linux, NetworkManager must manage the adapter.
- **Linux reports `nmcli` missing:** install/enable NetworkManager and make sure `nmcli` is on `PATH`.
- **UI cannot connect:** check that the backend is running on port 5000 and that `VITE_API_BASE_URL` matches it. Use `http://localhost:5000/api/health` to confirm service health.
- **Port 5000 is occupied:** stop the other service; the backend currently uses a fixed port. For frontend development with a different backend address, set `VITE_API_BASE_URL` before starting/building Vite.
- **Desktop notification does not appear:** enable notifications in Settings, grant browser/OS notification permission, and check that the network has newly transitioned into a suspicious/rogue state. Existing detections on the first loaded scan are suppressed to avoid a burst of notifications.
- **A network is classified unexpectedly:** inspect its score breakdown and reasons, review the trust list and thresholds, and confirm the adapter's reported SSID/BSSID/channel/security information. Detection is heuristic.

## Repository map

```text
backend/
  app.py                         Flask routes, scan monitor, Socket.IO, static UI hosting
  pyproject.toml                 Python dependencies and project metadata
  wifiguard/
    scanner/                     Windows/Linux scanner dispatch and parsers
    detection/engine.py          Rule weights, score calculation, explanations
    storage/db.py                SQLite schema, migrations, trusted APs, alerts, settings
src/
  App.tsx                        Navigation and page selection
  main.tsx                       React entry point
  context/BackendContext.tsx     Shared backend connection, scan state, notifications
  data/types.ts                  Frontend network and observation types
  lib/api.ts                     HTTP API client and wire types
  lib/adapt.ts                   Backend-to-display data conversion
  pages/                         Overview, Alerts, Trusted APs, and Settings screens
  components/                    Layout, tables, network inspector, and UI components
electron/
  main.js                        Desktop window, tray, backend lifecycle
  package.json                   Electron scripts and installer configuration
packaging/
  wifiguard.spec                 PyInstaller executable definition
  README.md                      Installer build notes
.github/workflows/
  build-desktop.yml              Manual Linux/Windows installer workflow
```
