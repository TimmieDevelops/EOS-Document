# EOS-Document
# Fortnite 38.11 — Neonite EOS Login Recovery

## Purpose

This document records how to restore local Fortnite 38.11 login when EOS authentication or Supervised Settings requests fail.

## Architecture

Neonite and EOS run as separate Node.js processes:

- Neonite API: HTTP port `5595`.
- EOS HTTPS proxy: HTTPS port `443`.
- EOS forwards requests to `127.0.0.1:5595`.
- SSL certificate: `ssl/lawinserver.crt`.
- SSL private key: `ssl/lawinserver.key`.

## Startup

Run `Start Neonite.bat` from the Neonite repository.

It starts:
1. `EOS/server.js` using a separate `node.exe` process.
2. `app.js` for the Neonite API.

EOS waits for Neonite to become available before listening on port 443.

To start EOS separately, run `EOS/Start EOS.bat`. Neonite must already be running.

## Required hosts entry

The local KWS hostname must resolve to the local machine:

```text
127.0.0.1 api.kws.ol.epicgames.com
```

The existing configuration also redirects `api.epicgames.dev` locally.

The SSL certificate must be valid and trusted for the hostnames Fortnite connects to.

## Original login problem

Fortnite 38.11 failed during Supervised Settings downloading.

The log showed:

```text
ELoginResult::SupervisedSettingsDownloadFailed
HttpStatus=401
errors.com.epicgames.k3s.invalid_token
Not a valid token
```

The KWS request was reaching Epic's public service instead of Neonite. Epic did not recognize the local Neonite authentication token.

## Resolution

1. Redirected `api.kws.ol.epicgames.com` to localhost.
2. Enabled HTTPS on port 443.
3. Routed KWS requests through Neonite's existing API routes.
4. Reused the existing `ApiController.epicSettings` action and `responses/epic-settings.json`.
5. Preserved Supervised Settings rather than disabling the feature.
6. Separated the HTTPS listener into its own EOS Node.js process.

## Update investigation

A source search found no Neonite self-updater, automatic Git pull/fetch, or automatic release checker.

`Start Neonite.bat` does contain a Node.js installation fallback using winget and installs dependencies when `node_modules` is missing. These are setup operations, not automatic Neonite updates, so they were retained.

## Verification

Both files passed:

```powershell
node --check app.js
node --check EOS/server.js
```

After the EOS split:

- KWS settings endpoint returned HTTP 200.
- EOS SDK endpoint returned HTTP 200.
- Port 443 was owned by the separate EOS `node.exe` process.
- Port 5595 was owned by the Neonite `node.exe` process.

Note: the curl checks used `-k`, so they verify HTTPS routing but do not independently verify Windows certificate trust.

## Troubleshooting

**Port 443 already in use**
- Check which process owns port 443.
- Do not terminate unrelated Node.js processes.
- Avoid starting a second EOS listener.

**EOS reports backend unavailable**
- Check whether Neonite is running.
- Confirm port 5595 is listening.

**Supervised Settings fails again**
- Inspect `FortniteGame.log`.
- Inspect `Neonite/logs/kws-requests.log`.
- Check the KWS hostname mapping and certificate.

## Important files

```text
Neonite/
├── app.js
├── Start Neonite.bat
├── EOS/
│   ├── server.js
│   └── Start EOS.bat
├── docs/
│   └── FORTNITE_38.11_LOCAL_LOGIN_RECOVERY.md
├── ssl/
│   ├── lawinserver.crt
│   └── lawinserver.key
└── logs/
    └── kws-requests.log
```

Backups created before separating EOS:

- `app.js.backup-before-eos-split-20261209`
- `Start Neonite.bat.backup-before-eos-split-20261209`

Review unrelated existing working-tree changes before committing to GitHub.
