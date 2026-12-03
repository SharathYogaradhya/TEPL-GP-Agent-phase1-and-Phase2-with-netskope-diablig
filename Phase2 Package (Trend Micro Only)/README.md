# Phase2 Package (Trend Micro Only)

Self-contained deployment package for Phase2, **for this site's remaining Trend Micro Web Security (TMWS) population only** — certificates + GlobalProtect + Portal/Prelogon auto-connect config + TMWS Enforcement Agent uninstall, once GlobalProtect is confirmed connected. Uses `TEPL Phase2 Windows-TrendMicro-v1.ps1`.

## Why this is a separate package from the main Netskope-based one

The customer migrated roughly 16,000 users total: ~12,000 already completed using the Netskope-based script (currently `v27` in the main `Phase2 Package` folder; `v25` was the version confirmed by the customer as working correctly, with zero-click GlobalProtect auto-connect validated on real hardware), and ~4,000 remaining who run Trend Micro Web Security (TMWS) Enforcement Agent instead of Netskope as their fallback security client.

This package is built directly from `v27`'s shared logic (certificates, GlobalProtect install/config, the connectivity safety gate) with **all Netskope code physically removed** — not just made unreachable by branching — and with the TMWS uninstall password fix confirmed live on 2026-12-01 (see below) applied on top.

Reasoning: the ~12,000 already-migrated users don't need anything run again, and the customer has explicitly confirmed `v25`/`v27` works as expected and does not want to see any new issue. Shipping a script that shares zero code with the proven Netskope path to the remaining ~4,000 TMWS users removes any possible regression risk to the already-happy population, rather than relying on branch logic being correct. The main `Phase2 Package` folder (currently at `v27`) remains completely untouched by this package.

## Deployment

1. Copy this entire `Phase2 Package (Trend Micro Only)` folder anywhere on the target machine — the folder can be named or placed anything, it finds its own certs/MSI relative to its own location (`$PSScriptRoot`).
2. Run `Phase2 Script\TEPL Phase2 Windows-TrendMicro-v1.ps1` as Administrator.
3. Watch progress / verify success in `Installation Logs\PANW-Phase2-Logs.txt` (created inside this same folder).

TMWS is only disabled/uninstalled once the script confirms GlobalProtect is actually connected (PanGPS running + tunnel adapter up + tunnel IP in `10.173.0.0/16`), waiting up to 5 minutes for that to happen (300 seconds, polling every 10s) to allow time for an interactive SSO/MFA login if the portal requires one. If that can't be confirmed within that window, TMWS is left untouched and the script says so in the log — re-run once GlobalProtect connects.

After the uninstall attempt, it also polls for up to 90 seconds to confirm TMWS is actually gone (folder + registry entry removed), instead of trusting the exit code alone.

## The TMWS uninstall mechanism (confirmed, not guessed)

Confirmed live on 2026-12-01 against a real TMWS-installed machine and Trend Micro's own `SilentSetup.bat` (extracted from the real `enforcement_agent.zip` deployment package, downloaded live from the customer's TMWS admin console):

```
msiexec /x {ProductCode} UP="<password>" /quiet /norestart
```

The MSI property is **`UP=`**, not `PASSWORD=` — an earlier reasoned-but-wrong guess (by analogy with Netskope/Apex One) that a real test proved incorrect: it still showed an interactive "Input Password" dialog instead of proceeding silently, even though `PASSWORD` happens to appear in the real `TMWSAgent.msi`'s own `SecureCustomProperties` list for some unrelated purpose. `UP=` is the exact property Trend Micro's own script passes the password as (`msiexec.exe /x "<path-to-TMWSAgent.msi>" /quiet UP="%1"`, with `%1` being `SilentSetup.bat`'s own first argument). A live test using the `UP=` property actually removed TMWS — confirmed by the registry entry being gone afterward.

Two real-world gotchas worth knowing if re-testing manually:
- `msiexec`'s own logging switch (`/l*v`) fails with exit code **1622** if the log path isn't writable by the current user (e.g. `C:\` root) — use a path under `%TEMP%` instead.
- Exit code **1618** ("another installation already in progress") can show up if a previous interactive password dialog from an earlier manual test attempt is still sitting open in the background, holding the Windows Installer lock — close any stray prompt/`msiexec.exe` process before retrying.
- The script must run elevated — a non-elevated attempt fails with MSI error **1730** ("You must be an Administrator to remove this application"), independent of the password question.

The uninstall password (`Trend$321!`) is cached locally on each endpoint at the time its install package was downloaded from the TMWS admin console — it does not retroactively update if changed later in the console. If this password fails on a specific machine, that machine's locally-cached password may differ from the current one; Trend Micro's own documented recovery is to download a fresh package with the new password, run the installer with "Modify", restart, then retry the uninstall.

## Contents

```
<this folder, wherever you place it>\
├── Certificates\
│   ├── TEPL-Root-CA.pem
│   ├── Forward-Trust-CA.pem
│   ├── Forward-Trust-CA-ECDSA.pem
│   ├── TEPL-PreLogon-CA.pem              (Prelogon Root CA, no private key)
│   └── TEPL-PreLogon-MachineCert.pfx     (Prelogon Machine cert + private key)
├── Installation File\
│   └── GlobalProtect64.msi        (bundled — no separate download needed)
├── Installation Logs\
│   └── PANW-Phase2-Logs.txt       (created by the script on first run)
└── Phase2 Script\
    └── TEPL Phase2 Windows-TrendMicro-v1.ps1
```

Everything outside the TMWS-specific logic (certificate install, GlobalProtect install/config, Portal/Prelogon auto-connect, the GlobalProtect-connected safety gate, elevation check, logging) is identical to the main package's `v27` — this package only removes the Netskope code path and corrects the TMWS uninstall property, it does not change any of the shared GlobalProtect/certificate logic.

This package carries a copy of `Phase2 Script (Trend Micro Only)/TEPL Phase2 Windows-TrendMicro-v1.ps1` at the repo root — that original file is never modified. If a future version becomes the recommended one, update the copy in this package rather than editing v1 in place.
