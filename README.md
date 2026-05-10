# Web Linux Terminal with Google Drive Sync

---

## 🔌 Port Guide

| Port | Service | Notes |
|------|---------|-------|
| **7681** | ttyd web terminal | Main access |
| **2222** | SSH | Alternative access |
| **1000** | **RESERVED** | ZeroClaw daemon |

> ⚠️ Port 1000 is reserved for the ZeroClaw daemon. Do NOT use it for ttyd.

---

## 📁 Files

- `Dockerfile` — Ubuntu + ttyd + SSH + rclone
- `start.sh` — Startup: restore from Drive, SSH, sync loop, ttyd
- `welcome.sh` — Login banner
- `render.yaml` — Render deployment
- `docker-compose.yml` — Local testing
- `README.md` — This file

---

## 🔧 Google Drive Setup (one-time)

### Step 1 — Configure rclone locally

Install rclone on your PC: https://rclone.org/downloads/
```bash
rclone config
```
- Choose: `n` (new remote)
- Name: `gdrive`
- Storage type: `drive` (Google Drive)
- Follow OAuth flow in browser
- Finish config

### Step 2 — Get your rclone config as base64

On Linux/Mac:
```bash
base64 ~/.config/rclone/rclone.conf
```

On Windows (PowerShell):
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:APPDATA\rclone\rclone.conf"))
```

Copy the entire base64 output.

### Step 3 — Add to Render environment

Render Dashboard → your service → Environment → Add variable:
```
RCLONE_CONFIG_BASE64 = (paste base64 string)
```
Redeploy.

---

## 💾 How sync works

| Event | What happens |
|-------|-------------|
| Container starts | Downloads all files from `gdrive:terminal-home` → `/home/termuser` |
| Every 5 minutes | Uploads changes from `/home/termuser` → `gdrive:terminal-home` |
| Container stops/restarts | Next startup restores everything from Drive |

Files are stored in a folder called `terminal-home` in your Google Drive root.

---

## 🚀 Deploy to Render

1. Push all files to GitHub
2. Render → New → Blueprint → connect repo
3. Set `SSH_PASSWORD` and `RCLONE_CONFIG_BASE64` in Environment
4. Deploy ✅

---

## 🧪 Local Testing

```bash
docker-compose up --build
# Web terminal: http://localhost:7681
# SSH: ssh -p 2222 termuser@localhost
```

---

## 📡 ZeroClaw Integration

Port 1000 is reserved for the ZeroClaw daemon. To integrate:

1. Deploy the container on Render (port 7681 for web terminal)
2. On your local ZeroClaw server, the daemon can reach this container via the serveo.net SSH tunnel on a dynamic port
3. Configure your ZeroClaw gateway to use a different port (e.g., 10001) to avoid conflicts