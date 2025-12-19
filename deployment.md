# Pixel Streaming Deployment Guide
## Complete Setup, Redeployment, and Troubleshooting

This guide covers everything from initial setup to updating your game, written in simple language.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Deployment (First Time Setup)](#initial-deployment)
3. [Redeploying/Updating the Game](#redeploying-updating-the-game)
4. [Troubleshooting Common Issues](#troubleshooting-common-issues)
5. [Important Files and Paths](#important-files-and-paths)

---

## Prerequisites

### What You Need Before Starting

1. **AWS EC2 Windows Instance**
   - Instance type: **G4dn** (or any GPU-enabled instance)
   - OS: **Windows Server 2019/2022**
   - GPU: **NVIDIA Tesla T4** (or compatible)
   - **Elastic IP** assigned to your instance (so the IP doesn't change)

2. **Software Installed on EC2**
   - **Node.js** (v16 or later) - [Download here](https://nodejs.org/)
   - **NVIDIA GRID Drivers** (for GPU in WDDM mode)
   - **Visual C++ Redistributable** (usually comes with Windows)

3. **Separate TURN Server (Ubuntu EC2)**
   - A second EC2 instance running Ubuntu
   - **Coturn** TURN server installed
   - **Elastic IP** assigned
   - Ports **3478 (UDP/TCP)** and **49152-65535 (UDP)** open in Security Group

4. **Game Files**
   - Your packaged Unreal Engine game (`BeyondBims2.exe` and all dependencies)
   - The `Engine` folder (must be in the right location)

---

## Initial Deployment

### Step 1: Prepare Your EC2 Windows Instance

1. **Connect via RDP** to your Windows EC2 instance
2. **Create the main folder structure:**
   ```powershell
   New-Item -ItemType Directory -Path "C:\PixelStreaming" -Force
   New-Item -ItemType Directory -Path "C:\PixelStreaming\run" -Force
   New-Item -ItemType Directory -Path "C:\PixelStreaming\run\logs" -Force
   ```

3. **Copy your game files** to:
   ```
   C:\PixelStreaming\BeyondBims2\
   ```
   - The `BeyondBims2.exe` should be at: `C:\PixelStreaming\BeyondBims2\Binaries\Win64\BeyondBims2.exe`
   - The `Engine` folder should be at: `C:\PixelStreaming\Engine\`

### Step 2: Download Pixel Streaming Infrastructure

1. **Navigate to the Pixel Streaming folder:**
   ```powershell
   Set-Location "C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers"
   ```

2. **Run the download script:**
   ```powershell
   .\get_ps_servers.bat
   ```
   This downloads the SignallingWebServer and Frontend files.

3. **Install Node.js dependencies:**
   ```powershell
   Set-Location "C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer"
   npm install
   npm run build
   ```

### Step 3: Configure GPU (NVIDIA Tesla T4)

**Important:** The GPU must be in **WDDM mode** (not TCC mode) for DirectX to work.

1. **Check current GPU mode:**
   ```powershell
   nvidia-smi
   ```
   Look for "WDDM" or "TCC" in the output.

2. **If it shows TCC, install NVIDIA GRID drivers:**
   - Download from AWS: `https://ec2-windows-nvidia-drivers.s3.amazonaws.com/grid-17.4/552.22_grid_win10_win11_server2022_server2025_dch_64bit_international_aws_swl.exe`
   - Install the driver
   - Reboot the instance

3. **Verify WDDM mode:**
   ```powershell
   nvidia-smi
   ```
   Should now show WDDM mode.

### Step 4: Set Up TURN Server (Separate Ubuntu EC2)

**Why TURN Server?** External users behind firewalls need a TURN server to relay video traffic.

1. **On your Ubuntu EC2 instance, install Coturn:**
   ```bash
   sudo apt update
   sudo apt install -y coturn
   ```

2. **Configure Coturn** (`/etc/turnserver.conf`):
   ```conf
   listening-port=3478
   fingerprint
   lt-cred-mech
   realm=pixelstreaming
   user=psuser:YOUR_STRONG_PASSWORD_HERE
   external-ip=YOUR_PUBLIC_IP/YOUR_PRIVATE_IP
   listening-ip=YOUR_PRIVATE_IP
   relay-ip=YOUR_PRIVATE_IP
   min-port=49152
   max-port=65535
   no-multicast-peers
   no-loopback-peers
   no-tls
   no-dtls
   verbose
   ```

   **Replace:**
   - `YOUR_PUBLIC_IP` = Your Ubuntu EC2's Elastic IP (e.g., `13.53.227.85`)
   - `YOUR_PRIVATE_IP` = Your Ubuntu EC2's private IP (e.g., `172.31.17.71`)
   - `YOUR_STRONG_PASSWORD_HERE` = A strong password (remember this!)

3. **Start Coturn:**
   ```bash
   sudo systemctl enable coturn
   sudo systemctl start coturn
   ```

4. **Open ports in AWS Security Group:**
   - **Inbound:** UDP 3478, TCP 3478, UDP 49152-65535

### Step 5: Configure SignallingWebServer

1. **Edit the config file:**
   ```
   C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer\config.json
   ```

2. **Set it to this (replace TURN server details with yours):**
   ```json
   {
     "log_folder": "logs",
     "log_level_console": "info",
     "log_level_file": "info",
     "streamer_port": "8888",
     "player_port": "80",
     "sfu_port": "8889",
     "serve": true,
     "http_root": "www",
     "homepage": "player.html",
     "https": false,
     "https_port": 443,
     "ssl_key_path": "certificates/client-key.pem",
     "ssl_cert_path": "certificates/client-cert.pem",
     "https_redirect": true,
     "rest_api": false,

     "peer_options": {
       "iceServers": [
         { "urls": ["stun:stun.l.google.com:19302"] },
         {
           "urls": [
             "turn:YOUR_TURN_PUBLIC_IP:3478?transport=udp",
             "turn:YOUR_TURN_PUBLIC_IP:3478?transport=tcp"
           ],
           "username": "psuser",
           "credential": "YOUR_TURN_PASSWORD"
         }
       ]
     },

     "log_config": true,
     "stdin": false,
     "console_messages": "verbose"
   }
   ```

   **Replace:**
   - `YOUR_TURN_PUBLIC_IP` = Your TURN server's public IP
   - `YOUR_TURN_PASSWORD` = The password you set in `turnserver.conf`

### Step 6: Fix Frontend (Prevent localhost Issues)

**Why?** The frontend sometimes hardcodes `ws://localhost/`, which breaks external access.

1. **Edit `player.html`:**
   ```
   C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer\www\player.html
   ```

   **Replace entire file with:**
   ```html
   <!doctype html>
   <html style="width:100%;height:100%">
   <head>
     <meta charset="utf-8">
     <meta name="viewport" content="width=device-width,initial-scale=1">
     <title>Pixel Streaming</title>

     <script>
       // This file exists ONLY to ensure external clients NEVER use ws://localhost.
       // It forces `ss` to be this same host (public IP / domain) before loading the real app.

       const u = new URL(window.location.href);
       const wsProto = (location.protocol === "https:") ? "wss://" : "ws://";

       // If user didn't explicitly provide ss=..., set it to this host.
       if (!u.searchParams.get("ss")) {
         u.searchParams.set("ss", wsProto + location.host);
       }

       // Load the real frontend entry.
       u.pathname = u.pathname.replace(/player\.html$/i, "index.html");
       window.location.replace(u.toString());
     </script>
   </head>
   <body></body>
   </html>
   ```

2. **Edit `index.html`:**
   ```
   C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer\www\index.html
   ```

   **Add this script block at the very top of `<head>` (before any other `<script>` tags):**
   ```html
   <script>
     // Clear any cached frontend settings that might force localhost.
     try { localStorage.clear(); sessionStorage.clear(); } catch (e) {}

     // Ensure ss= points at THIS host.
     (function () {
       const u = new URL(window.location.href);
       const wsProto = (location.protocol === "https:") ? "wss://" : "ws://";
       const desired = wsProto + location.host;

       const ss = u.searchParams.get("ss");
       if (!ss || ss.includes("localhost") || ss.startsWith("ws://127") || ss.startsWith("wss://127")) {
         u.searchParams.set("ss", desired);
         history.replaceState(null, "", u.toString());
       }

       // Save for the WebSocket shim below
       window.__FORCED_SS__ = u.searchParams.get("ss");
     })();

     // CRITICAL SHIM:
     // If the bundled frontend tries to connect to ws://localhost/, rewrite it to this server host.
     (function () {
       const NativeWebSocket = window.WebSocket;
       if (!NativeWebSocket) return;

       function rewriteWsUrl(url) {
         if (typeof url !== "string") return url;

         // Only rewrite obvious bad targets.
         if (!/^wss?:\/\/(localhost|127\.0\.0\.1|127)(:|\/|$)/i.test(url)) return url;

         // Prefer the forced ss host.
         const forced = window.__FORCED_SS__;
         if (forced && /^wss?:\/\//i.test(forced)) {
           try {
             const bad = new URL(url);
             const good = new URL(forced);
             bad.protocol = good.protocol;
             bad.hostname = good.hostname;
             if (good.port) bad.port = good.port;
             return bad.toString();
           } catch (e) {}
         }

         // Fallback: same host as page.
         try {
           const bad = new URL(url);
           bad.protocol = (location.protocol === "https:") ? "wss:" : "ws:";
           bad.hostname = location.hostname;
           if (location.port) bad.port = location.port;
           return bad.toString();
         } catch (e) {}

         return url;
       }

       window.WebSocket = function (url, protocols) {
         const newUrl = rewriteWsUrl(url);
         return (protocols !== undefined)
           ? new NativeWebSocket(newUrl, protocols)
           : new NativeWebSocket(newUrl);
       };
       window.WebSocket.prototype = NativeWebSocket.prototype;
     })();
   </script>
   ```

### Step 7: Set Up Task Scheduler (Auto-Start)

1. **Copy the PowerShell scripts** to:
   ```
   C:\PixelStreaming\run\
   ```
   Files needed:
   - `Start-Signalling.ps1`
   - `Start-Game.ps1`
   - `Create-Tasks.ps1`

2. **Create the scheduled tasks:**
   ```powershell
   Set-Location C:\PixelStreaming\run
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Create-Tasks.ps1 `
     -InteractiveUser "Administrator" `
     -SignallingDir "C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer" `
     -GameExe "C:\PixelStreaming\BeyondBims2\Binaries\Win64\BeyondBims2.exe" `
     -PixelStreamingURL "ws://127.0.0.1:8888"
   ```
   **Replace `Administrator` with your Windows username if different.**

3. **Start the tasks:**
   ```powershell
   schtasks /Run /TN "PixelStreaming-Signalling"
   schtasks /Run /TN "PixelStreaming-Game"
   ```

4. **Verify they're running:**
   ```powershell
   Get-Process node -ErrorAction SilentlyContinue
   Get-Process BeyondBims2 -ErrorAction SilentlyContinue
   ```

### Step 8: Configure Windows (Keep Running After RDP Disconnect)

1. **Open Group Policy Editor:**
   ```powershell
   gpedit.msc
   ```

2. **Navigate to:**
   ```
   Computer Configuration -> Administrative Templates -> Windows Components -> 
   Remote Desktop Services -> Remote Desktop Session Host -> Session Time Limits
   ```

3. **Set these policies:**
   - **Set time limit for disconnected sessions:** `Enabled` → `Never`
   - **End session when time limits are reached:** `Disabled`

4. **Disconnect RDP without logging off:**
   ```powershell
   tscon $env:SESSIONNAME /dest:console
   ```

### Step 9: Open AWS Security Group Ports

**On your Windows EC2 Security Group, open:**
- **Port 80 (TCP)** - Web player
- **Port 8888 (TCP)** - Streamer connection
- **Port 8889 (TCP)** - SFU (if using)

### Step 10: Test

1. **Open in browser (from your laptop):**
   ```
   http://YOUR_WINDOWS_EC2_PUBLIC_IP/
   ```

2. **You should see the game streaming!**

---

## Redeploying/Updating the Game

### When to Redeploy

- You've updated the game executable
- You've changed game content (PAK files)
- You need to update the Engine folder

### Steps to Redeploy

1. **Stop the current game:**
   ```powershell
   schtasks /End /TN "PixelStreaming-Game"
   Get-Process BeyondBims2 -ErrorAction SilentlyContinue | Stop-Process -Force
   ```

2. **Backup old files (optional but recommended):**
   ```powershell
   Copy-Item -Path "C:\PixelStreaming\BeyondBims2" -Destination "C:\PixelStreaming\BeyondBims2-backup-$(Get-Date -Format 'yyyyMMdd-HHmmss')" -Recurse
   ```

3. **Copy new game files:**
   - Replace `C:\PixelStreaming\BeyondBims2\` with your new game files
   - Replace `C:\PixelStreaming\Engine\` if Engine was updated

4. **Verify paths are correct:**
   ```powershell
   Test-Path "C:\PixelStreaming\BeyondBims2\Binaries\Win64\BeyondBims2.exe"
   Test-Path "C:\PixelStreaming\Engine\Binaries\ThirdParty\Ogg\Win64\VS2015\libogg_64.dll"
   ```

5. **Restart the game task:**
   ```powershell
   schtasks /Run /TN "PixelStreaming-Game"
   ```

6. **Check logs:**
   ```powershell
   Get-Content C:\PixelStreaming\run\logs\game-*-stderr.log -Tail 50
   ```

### Updating SignallingWebServer Configuration

If you need to change TURN server or other settings:

1. **Edit `config.json`:**
   ```
   C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer\config.json
   ```

2. **Restart signalling:**
   ```powershell
   schtasks /End /TN "PixelStreaming-Signalling"
   Get-Process node -ErrorAction SilentlyContinue | Stop-Process -Force
   schtasks /Run /TN "PixelStreaming-Signalling"
   ```

---

## Troubleshooting Common Issues

### Issue 1: "Cannot find module '...cirrus.js'"

**Problem:** SignallingWebServer files are missing or not built.

**Fix:**
```powershell
Set-Location "C:\PixelStreaming\BeyondBims2\Samples\PixelStreaming\WebServers\SignallingWebServer"
npm install
npm run build
```

---

### Issue 2: "Failed to load DLL ...libogg_64.dll"

**Problem:** Engine folder is in the wrong location.

**Fix:**
- Engine folder must be at: `C:\PixelStreaming\Engine\`
- Not at: `C:\PixelStreaming\BeyondBims2\Engine\`

**Move it:**
```powershell
Move-Item -Path "C:\PixelStreaming\BeyondBims2\Engine" -Destination "C:\PixelStreaming\Engine"
```

---

### Issue 3: "DirectX 12 is not supported on your system"

**Problem:** GPU is in TCC mode instead of WDDM mode.

**Fix:**
1. Install NVIDIA GRID drivers (see Step 3 in Initial Deployment)
2. Reboot the instance
3. Verify with `nvidia-smi`

---

### Issue 4: "WebSocket connection to 'ws://localhost/' failed" (External Users)

**Problem:** Frontend is trying to connect to localhost instead of your server.

**Fix:**
1. Make sure you've updated `player.html` and `index.html` (see Step 6)
2. Clear browser cache (or use Incognito mode)
3. Check that `config.json` has `"homepage": "player.html"`

---

### Issue 5: "EADDRINUSE: address already in use :::80"

**Problem:** Another process is using port 80 (or 8888, 8889).

**Fix:**
```powershell
# Find what's using port 80
netstat -ano | findstr ":80 "

# Stop the process (replace PID with the number from above)
Stop-Process -Id PID -Force

# Then restart signalling
schtasks /Run /TN "PixelStreaming-Signalling"
```

---

### Issue 6: "Last Result: 1" in Task Scheduler

**Problem:** The PowerShell script crashed before starting the process.

**Fix:**
1. **Check bootstrap error logs:**
   ```powershell
   Get-Content C:\PixelStreaming\run\logs\signalling-bootstrap-error.log -Tail 200
   Get-Content C:\PixelStreaming\run\logs\game-bootstrap-error.log -Tail 200
   ```

2. **Run manually to see the error:**
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\PixelStreaming\run\Start-Signalling.ps1 -Once
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\PixelStreaming\run\Start-Game.ps1 -Once
   ```

3. **Common causes:**
   - Node.js not found → Install Node.js or check PATH
   - Game exe path wrong → Verify path in `Create-Tasks.ps1`
   - SignallingWebServer folder missing → Run `get_ps_servers.bat` again

---

### Issue 7: Game Shows "WEBRTC CONNECTION NEGOTIATED" but No Video (External Users)

**Problem:** External users can't reach your private IP addresses. Need TURN server.

**Fix:**
1. **Verify TURN server is running:**
   ```bash
   # On Ubuntu TURN server
   sudo systemctl status coturn
   ```

2. **Check `config.json` has correct TURN server details:**
   - Public IP
   - Username and password match `turnserver.conf`

3. **Test TURN server from Windows EC2:**
   ```powershell
   Test-NetConnection -ComputerName YOUR_TURN_PUBLIC_IP -Port 3478
   ```

4. **Open UDP ports 49152-65535 in TURN server Security Group**

---

### Issue 8: Game Doesn't Start After Reboot

**Problem:** Task Scheduler isn't configured correctly, or user isn't logged in.

**Fix:**
1. **Check tasks exist:**
   ```powershell
   schtasks /Query /TN "PixelStreaming-Signalling"
   schtasks /Query /TN "PixelStreaming-Game"
   ```

2. **If game task fails, it needs user to be logged in:**
   - Either manually RDP in after reboot
   - Or set up Windows AutoLogon (advanced)

3. **Verify tasks are enabled:**
   ```powershell
   schtasks /Query /TN "PixelStreaming-Signalling" /V /FO LIST | findstr "State"
   schtasks /Query /TN "PixelStreaming-Game" /V /FO LIST | findstr "State"
   ```
   Should show "Enabled"

---

### Issue 9: Game Crashes Immediately

**Problem:** Missing DLLs, wrong Engine path, or GPU issue.

**Fix:**
1. **Check game logs:**
   ```powershell
   Get-Content "C:\PixelStreaming\BeyondBims2\Saved\Logs\BeyondBims2.log" -Tail 100
   ```

2. **Verify Engine folder location:**
   ```powershell
   Test-Path "C:\PixelStreaming\Engine\Binaries\ThirdParty\Ogg\Win64\VS2015\libogg_64.dll"
   ```

3. **Check GPU:**
   ```powershell
   nvidia-smi
   ```
   Should show WDDM mode

---

### Issue 10: Can't Access from External Browser

**Problem:** Security Group ports not open, or Windows Firewall blocking.

**Fix:**
1. **Check AWS Security Group:**
   - Port 80 (TCP) must be open to `0.0.0.0/0`

2. **Check Windows Firewall:**
   ```powershell
   # Allow port 80
   New-NetFirewallRule -DisplayName "Pixel Streaming HTTP" -Direction Inbound -LocalPort 80 -Protocol TCP -Action Allow
   New-NetFirewallRule -DisplayName "Pixel Streaming Streamer" -Direction Inbound -LocalPort 8888 -Protocol TCP -Action Allow
   ```

3. **Test from Windows EC2 itself:**
   ```powershell
   Invoke-WebRequest http://127.0.0.1/player.html -UseBasicParsing
   ```
   Should return 200 OK

---

## Important Files and Paths

### Windows EC2 Paths

```
C:\PixelStreaming\
├── BeyondBims2\
│   ├── Binaries\Win64\
│   │   └── BeyondBims2.exe          ← Game executable
│   ├── Samples\PixelStreaming\WebServers\
│   │   ├── SignallingWebServer\
│   │   │   ├── dist\index.js        ← Signalling server code
│   │   │   ├── config.json          ← Configuration (TURN server, ports)
│   │   │   └── www\
│   │   │       ├── index.html       ← Main frontend (with WebSocket shim)
│   │   │       └── player.html      ← Redirect page
│   │   └── get_ps_servers.bat       ← Downloads Pixel Streaming files
│   └── Saved\Logs\
│       └── BeyondBims2.log          ← Game logs
├── Engine\                           ← Engine folder (must be here, not in BeyondBims2)
│   └── Binaries\ThirdParty\...
└── run\
    ├── Start-Signalling.ps1          ← Starts signalling server
    ├── Start-Game.ps1                ← Starts game
    ├── Create-Tasks.ps1              ← Creates Task Scheduler tasks
    └── logs\
        ├── signalling-*-stdout.log   ← Signalling output
        ├── signalling-*-stderr.log   ← Signalling errors
        ├── game-*-stdout.log          ← Game output
        └── game-*-stderr.log          ← Game errors
```

### TURN Server (Ubuntu) Paths

```
/etc/turnserver.conf                  ← TURN server configuration
/var/log/turnserver.log               ← TURN server logs (if enabled)
```

### Key Configuration Values

| Setting | Location | Default/Example |
|---------|----------|-----------------|
| Player Port | `config.json` → `player_port` | `80` |
| Streamer Port | `config.json` → `streamer_port` | `8888` |
| TURN Server IP | `config.json` → `peer_options.iceServers` | Your TURN server's public IP |
| TURN Username | `config.json` → `peer_options.iceServers[1].username` | `psuser` |
| TURN Password | `config.json` → `peer_options.iceServers[1].credential` | Must match `turnserver.conf` |
| Game Executable | `Start-Game.ps1` → `$GameExe` | `C:\PixelStreaming\BeyondBims2\Binaries\Win64\BeyondBims2.exe` |

---

## Quick Reference Commands

### Check if Services Are Running
```powershell
Get-Process node -ErrorAction SilentlyContinue
Get-Process BeyondBims2 -ErrorAction SilentlyContinue
```

### View Recent Logs
```powershell
Get-Content C:\PixelStreaming\run\logs\signalling-*-stderr.log -Tail 50
Get-Content C:\PixelStreaming\run\logs\game-*-stderr.log -Tail 50
Get-Content C:\PixelStreaming\BeyondBims2\Saved\Logs\BeyondBims2.log -Tail 50
```

### Restart Everything
```powershell
schtasks /End /TN "PixelStreaming-Signalling"
schtasks /End /TN "PixelStreaming-Game"
Get-Process node -ErrorAction SilentlyContinue | Stop-Process -Force
Get-Process BeyondBims2 -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep -Seconds 2
schtasks /Run /TN "PixelStreaming-Signalling"
Start-Sleep -Seconds 5
schtasks /Run /TN "PixelStreaming-Game"
```

### Check Ports
```powershell
netstat -ano | findstr ":80 "
netstat -ano | findstr ":8888 "
netstat -ano | findstr ":8889 "
```

### Disconnect RDP Without Logging Off
```powershell
tscon $env:SESSIONNAME /dest:console
```

---

## Support

If you encounter issues not covered here:

1. **Check the logs first** (see Quick Reference Commands above)
2. **Run scripts manually** with `-Once` flag to see exact errors
3. **Verify all paths** match what's documented in "Important Files and Paths"
4. **Check AWS Security Groups** and Windows Firewall rules

---

**Last Updated:** December 2025

