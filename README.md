# TCL Google TV / Android TV — NextDNS Denylist

**Blocks:** TCL telemetry/ads, Samba TV ACR, Google TV platform telemetry, third-party ad networks  
**Safe:** Does NOT block Play Store, updates, DRM, streaming apps, sign-in, NTP, cert validation  
**Source:** tcl-tv-despy, PCTestAdmin/tv-blocklist, fightback-consumer-tv, dimitarmartinov/TCL_TVs_blocklist  
**Last updated:** 2026-12-08

---

## Files

| File | Purpose |
|------|---------|
| `nextdns-denylist.txt` | 84 domains to block (raw list for manual import) |
| `blocklists.txt` | Source URLs for automated sync (points to `nextdns-denylist.txt`) |
| `.github/workflows/update-nextdns.yml` | GitHub Action — daily sync to NextDNS denylist |

---

## Quick Start (Manual)

**Option 1: NextDNS Blocklists (auto-sync)**
1. NextDNS Dashboard → Settings → **Blocklists** → **Add a blocklist**
2. Paste: `https://raw.githubusercontent.com/MojoJojoSK/TCL_GoogleTV_BlockList/main/nextdns-denylist.txt`
3. Save — syncs automatically

**Option 2: NextDNS Denylist (one-time)**
1. NextDNS Dashboard → Settings → **Denylist**
2. Paste contents of `nextdns-denylist.txt` (multi-line)
3. Save

---

## Automated Sync via GitHub Actions

This repo includes a workflow that pushes the blocklist to your NextDNS denylist daily (or on demand), with stale-domain cleanup and optional profile targeting.

### 1. Fork this repository

Click **Fork** → **Create fork** — you now have `github.com/<your-user>/TCL_GoogleTV_BlockList`

### 2. Add GitHub Actions Secrets

Go to your fork → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret Name | Required | Value |
|-------------|----------|-------|
| `NEXTDNS_ACCOUNT_1_API_KEY` | **Yes** | Your NextDNS API key (from `my.nextdns.io` → API section) |
| `NEXTDNS_ACCOUNT_1_PROFILE` | No | Profile **name** or **ID** to target (e.g., `AggressiveBlock` or `3ce9fd`). If omitted, syncs to **all profiles** in the account. |

**To find your profile ID/name:**
```bash
# Using nextdnsctl locally (see below)
nextdnsctl profile list
# Output: ba2bc5  My First Profile
#         3ce9fd  AggressiveBlock
# Use either the ID (3ce9fd) or exact name (AggressiveBlock)
```

### 3. Enable the workflow

- **Actions** tab → **Update NextDNS Denylist** → **Enable workflow**
- Runs daily at 02:00 UTC (configurable in `.github/workflows/update-nextdns.yml` cron)
- Manual trigger: **Actions** → **Update NextDNS Denylist** → **Run workflow**

### 4. Add more blocklists (optional)

Edit `blocklists.txt` — one URL per line:
```
https://raw.githubusercontent.com/MojoJojoSK/TCL_GoogleTV_BlockList/main/nextdns-denylist.txt
https://raw.githubusercontent.com/ph00lt0/blocklist/master/domains.txt
https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/pro.txt
```

All sources are merged, deduplicated, and synced. Removing a URL cleans up its unique domains on next run.

---

## Local Testing with nextdnsctl

```bash
# Install
pip install nextdnsctl  # or: uv pip install nextdnsctl

# Authenticate (stores key in ~/.config/nextdnsctl.yaml)
nextdnsctl auth login

# List profiles
nextdnsctl profile list

# Test import (dry-run)
nextdnsctl denylist import AggressiveBlock nextdns-denylist.txt --dry-run

# Actual import
nextdnsctl denylist import AggressiveBlock nextdns-denylist.txt
```

---

## What Gets Blocked (Summary)

- **TCL/Leiniao/Cedock** — telemetry, ads, push, new-user tracking, logging
- **Samba TV ACR** + Alphonso, Flingo, TV Interactive, Inscape — cross-vendor automatic content recognition
- **Google TV platform telemetry** — 3 verified `*-pa.googleapis.com` hosts
- **Third-party ad/analytics** — DoubleClick, Google Ads, SmartClip, SpotX, Smaato, Firebase/Crashlytics, Bugly

## What Stays Allowed (Intentional)

- `*.googleapis.com`, `play.google.com`, `*.gvt1.com` — Play Store, updates, DRM, sign-in
- `connectivitycheck.gstatic.com`, `connectivitycheck.android.com` — internet detection
- `time.google.com`, `ota.googlezip.net` — NTP, system updates
- `hw-tdp-o.api.leiniao.com`, `hwupgrade-o.api.leiniao.com` — TCL firmware updates
- All streaming CDNs (Netflix, YouTube, Prime, Spotify, etc.)
- OCSP/CRL cert revocation endpoints
- HbbTV catch-up apps, UK geolocation for BBC/ITVX

---

## Credits

- [ph00lt0/custom-blocklists-nextdns-updater](https://github.com/ph00lt0/custom-blocklists-nextdns-updater) — workflow pattern
- [aviv0404/tcl-tv-despy](https://github.com/aviv0404/tcl-tv-despy) — TCL telemetry analysis
- [PCTestAdmin/tv-blocklist](https://github.com/PCTestAdmin/tv-blocklist) — protection/block lists
- [dgomesbr/fightback-consumer-tv](https://github.com/dgomesbr/fightback-consumer-tv) — vendor endpoint docs
- [dimitarmartinov/TCL_TVs_blocklist](https://github.com/dimitarmartinov/TCL_TVs_blocklist) — tested TCL blocklist