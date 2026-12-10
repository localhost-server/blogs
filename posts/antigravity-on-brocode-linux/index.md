# How to Run Antigravity Desktop App on Android with BroCode Linux

![Zero tablet-to-PC transfers: run Google Antigravity natively on your Android tablet](./images/hero.jpg)

If you shoot videos, record audio, or code on an Android tablet, moving gigabytes of media to a PC just to use desktop AI tools breaks your flow. By running the official **Linux ARM64 Google Antigravity Desktop App** inside **[BroCode Linux (BroCU)](https://github.com/localhost-server/brocode-linux)** on your Android device, you can process local `/sdcard` videos, audio, and code right on the tablet—and drive the entire desktop UI natively from **Google Chrome** with zero file transfers.

This guide was built and verified end-to-end on a **Lenovo XT2571-1** (Android 16, 8-core ARM64 SoC, 11 GiB RAM) running Ubuntu 24.04.5 LTS via BroCode Linux.

---

## Video Walkthrough (End-to-End)

Watch the full end-to-end walkthrough—including live BroCode Linux terminal commands, real Google Antigravity Desktop Settings (`Enable Remote Control`), and the runtime switcher running directly on Android:

<video controls playsinline preload="metadata" poster="./images/hero.jpg">
  <source src="./video/antigravity-on-brocode-linux-guide.mp4" type="video/mp4" />
  <track kind="captions" src="./video/subtitles.vtt" srclang="en" label="English" />
  Your browser does not support HTML5 video. <a href="./video/antigravity-on-brocode-linux-guide.mp4">Download the MP4 video</a>.
</video>

- **Direct Video Link:** [antigravity-on-brocode-linux-guide.mp4](./video/antigravity-on-brocode-linux-guide.mp4) (`1440p 60fps`, `5m55s`)

---

## Essential Links & Prerequisites

| Resource | Link | Why You Need It |
| --- | --- | --- |
| **BroCode Linux (BroCU)** | [github.com/localhost-server/brocode-linux](https://github.com/localhost-server/brocode-linux) | Rootless Ubuntu 24.04 ARM64 environment on Android with native `bro-*` hardware bridges |
| **Google Antigravity Portal** | [antigravity.google](https://antigravity.google) | Official platform overview & documentation |
| **Linux ARM64 App Download** | [antigravity.google/download/?os=linux](https://antigravity.google/download/?os=linux) | Official `Antigravity.tar.gz` ARM64 desktop build (the Play Store listing targets Googlebook OS) |
| **Antigravity CLI (`agy`)** | [antigravity.google/docs/getting-started](https://antigravity.google/docs/getting-started/) | Optional terminal agent (`curl -fsSL https://antigravity.google/cli/install.sh \| bash`) |
| **Remote Control Docs** | [antigravity.google/docs/remote-control](https://antigravity.google/docs/remote-control/) | How Remote Control connects your local app to any browser |
| **Remote Control Dashboard** | [antigravity.google.com/remote](https://antigravity.google.com/remote) | Browser UI you'll open in Android Chrome to control your tablet |
| **Remote Agents (Cloud) Docs** | [antigravity.google/docs/remote-agents](https://antigravity.google/docs/remote-agents/) | Cloud VM alternative for GitHub/cloud-only tasks |

**Before you start:** Install [BroCode Linux](https://github.com/localhost-server/brocode-linux) on your ARM64 Android tablet/phone (at least ~2 GB free storage and 6+ GB RAM recommended) and have a Google Account ready.

---

## How the 4-Step Setup Works

![Beginner-friendly 4-step workflow for setting up Google Antigravity on an Android tablet](./images/setup-steps.jpg)

We use a temporary **noVNC** browser session only once to sign in and flip **Enable Remote Control** on. After that, you shut down VNC completely and run Antigravity headlessly under `Xvfb`, controlling it from Chrome at **[antigravity.google.com/remote](https://antigravity.google.com/remote)**.

---

## Option A: Let Another `agy` Agent Set Everything Up Automatically

Already have the [Antigravity CLI (`agy`)](https://antigravity.google/docs/getting-started/) running inside BroCode Linux? Copy and paste this single prompt into `agy` so it configures everything with all Android/PRoot fixes baked in:

```text
Set up the Linux ARM64 Google Antigravity Desktop App inside BroCode Linux under ~/apps/antigravity for headless Remote Control:
1. Download the latest Linux ARM64 Antigravity.tar.gz from https://antigravity.google/download/?os=linux and extract it to ~/apps/antigravity.
2. Using bro-boost, install via apt (--no-install-recommends): xvfb, tigervnc-standalone-server, openbox, novnc, websockify, dbus-x11, xclip, libgtk-3-0t64, libnss3, libgbm1, libasound2t64, libatk-bridge2.0-0t64, libdrm2, libxkbcommon0, libxshmfence1, libxss1, libxcomposite1, libxdamage1, libxrandr2, libcups2t64, libpango-1.0-0, libcairo2, fonts-dejavu-core, ca-certificates. Verify zero missing libs with ldd.
3. Fix Android userland integration: create /tmp/.X11-unix (chmod 1777) and symlink /usr/bin/xdg-open -> /usr/local/bin/xdg-open so Electron OAuth opens Android Chrome.
4. Create ~/apps/log-cap.py (50 MB hard cap on stdout/stderr so logs never fill disk), ~/apps/antigravity-stop.sh, ~/apps/antigravity-novnc.sh (Xtigervnc :1 + openbox + websockify on 127.0.0.1:6080 + live xclip -> bro-clipboard-set bridge), and ~/apps/antigravity-headless.sh (xvfb-run + dbus-run-session + --no-sandbox --no-zygote --disable-gpu --disable-logging --log-level=3 piped through log-cap.py).
5. Launch ~/apps/antigravity-novnc.sh, verify HTTP 200 on http://127.0.0.1:6080/vnc.html, and open http://127.0.0.1:6080/vnc.html?autoconnect=true&resize=scale via bro-open so I can sign in and toggle Settings -> Application -> Enable Remote Control ON.
6. Once I confirm Remote Control is ON, stop VNC, start ~/apps/antigravity-headless.sh, and verify RemoteControlEnabled: true in ~/.config/Antigravity/logs/language_server.log with flat log sizes.
```

---

## Option B: Step-by-Step Manual Setup

### Step 1 — Download the ARM64 App into `~/apps/antigravity`

Create a dedicated `~/apps` directory so all downloaded Linux apps and helper scripts live in one place. Check [antigravity.google/download/?os=linux](https://antigravity.google/download/?os=linux) for the latest ARM64 link (example uses `v2.39.0`):

```bash
mkdir -p ~/apps/tmp
curl -fSL "https://storage.googleapis.com/antigravity-public/antigravity-hub/2.39.0-6460267027103744/linux-arm/Antigravity.tar.gz" \
  -o ~/apps/tmp/Antigravity.tar.gz
tar -xzf ~/apps/tmp/Antigravity.tar.gz -C ~/apps/tmp
mv ~/apps/tmp/Antigravity-arm64 ~/apps/antigravity
rm -rf ~/apps/tmp
```

### Step 2 — Install Dependencies & Apply Android Userland Fixes

Wrap `apt` with `bro-boost` so Android keeps all 8 ARM64 cores awake without Doze throttling, then apply two one-time fixes:

- `/tmp/.X11-unix` (`1777`): prevents TigerVNC's `euid != 0` socket directory error.
- `/usr/bin/xdg-open` symlink: Electron looks in `/usr/bin/xdg-open`, while BroCode Linux places its Android browser bridge at `/usr/local/bin/xdg-open`.

```bash
bro-boost sudo apt-get update && bro-boost sudo apt-get install -y --no-install-recommends \
  xvfb tigervnc-standalone-server openbox novnc websockify dbus-x11 xclip \
  libgtk-3-0t64 libnss3 libgbm1 libasound2t64 libatk-bridge2.0-0t64 \
  libdrm2 libxkbcommon0 libxshmfence1 libxss1 libxcomposite1 libxdamage1 \
  libxrandr2 libcups2t64 libpango-1.0-0 libcairo2 fonts-dejavu-core ca-certificates

sudo mkdir -p /tmp/.X11-unix && sudo chmod 1777 /tmp/.X11-unix
sudo ln -sf /usr/local/bin/xdg-open /usr/bin/xdg-open

# Verify zero missing shared libraries
ldd ~/apps/antigravity/antigravity | grep "not found" || echo "ALL_LIBS_FOUND"
```

### Step 3 — Create the Helper Scripts in `~/apps/`

These four small scripts handle every Linux-on-Android gotcha automatically:
- **`--no-sandbox --disable-gpu`**: required for Electron inside an unprivileged Android Linux container.
- **`--no-zygote --disable-logging --log-level=3`**: prevents Chromium zygote `ENOSYS` CPU spin loops under PRoot and eliminates noisy stderr spam.
- **`log-cap.py`**: enforces a strict 50 MB cap on the headless log file so storage can never fill up.
- **`antigravity-clip-sync`**: mirrors the X11 clipboard (`DISPLAY=:1`) into Android's clipboard via `bro-clipboard-set` so copying an OAuth link inside noVNC pastes straight into Android Chrome.

Create **`~/apps/log-cap.py`**:

```python
#!/usr/bin/env python3
import sys

path = sys.argv[1]
max_bytes = int(sys.argv[2]) if len(sys.argv) > 2 else 50 * 1024 * 1024

f = open(path, "wb", buffering=0)
written = 0
try:
    for line in sys.stdin.buffer:
        if written + len(line) > max_bytes:
            f.close()
            f = open(path, "wb", buffering=0)
            written = 0
        f.write(line)
        written += len(line)
finally:
    f.close()
```

Create **`~/apps/antigravity-stop.sh`**:

```bash
#!/usr/bin/env bash
set -u
pkill -f "[a]ntigravity-clip-sync" 2>/dev/null || true
pkill -f "[/]home/bro/apps/antigravity/antigravity" 2>/dev/null || true
pkill -f "[l]og-cap.py" 2>/dev/null || true
pkill -f "[w]ebsockify.*6080" 2>/dev/null || true
pkill -f "[X]tigervnc :1" 2>/dev/null || true
pkill -f "[X]vfb" 2>/dev/null || true
pkill -x openbox 2>/dev/null || true
sleep 0.5
pkill -9 -f "[/]home/bro/apps/antigravity/antigravity" 2>/dev/null || true
pkill -9 -f "[X]tigervnc :1" 2>/dev/null || true
rm -f /tmp/.X1-lock /tmp/.X11-unix/X1 2>/dev/null || true
echo "Stopped Antigravity and virtual display services."
```

Create **`~/apps/antigravity-novnc.sh`** (one-time browser GUI setup):

```bash
#!/usr/bin/env bash
set -euo pipefail
APP_DIR="$HOME/apps/antigravity"
LOG_DIR="$HOME/apps/logs"
mkdir -p "$LOG_DIR"

"$HOME/apps/antigravity-stop.sh" >/dev/null 2>&1 || true
[ -d /tmp/.X11-unix ] || (sudo mkdir -p /tmp/.X11-unix && sudo chmod 1777 /tmp/.X11-unix)

setsid Xtigervnc :1 -geometry 1280x800 -depth 24 -SecurityTypes None -localhost yes -rfbport 5901 \
  >"$LOG_DIR/vnc.log" 2>&1 </dev/null &
VNC_PID=$!

for _ in $(seq 1 20); do [ -S /tmp/.X11-unix/X1 ] && break; sleep 0.25; done
DISPLAY=:1 setsid openbox >"$LOG_DIR/openbox.log" 2>&1 </dev/null &

# Mirror X11 clipboard -> Android clipboard automatically
setsid bash -c '
  exec -a antigravity-clip-sync bash -c '\''
    LAST=""
    while kill -0 '"$VNC_PID"' 2>/dev/null; do
      CUR="$(DISPLAY=:1 xclip -o -selection clipboard 2>/dev/null || true)"
      if [ -n "$CUR" ] && [ "$CUR" != "$LAST" ]; then
        LAST="$CUR"
        bro-clipboard-set "$CUR" >/dev/null 2>&1 || true
      fi
      sleep 0.5
    done
  '\''
' >"$LOG_DIR/clip-sync.log" 2>&1 </dev/null &

setsid websockify --web=/usr/share/novnc 127.0.0.1:6080 127.0.0.1:5901 \
  >"$LOG_DIR/novnc.log" 2>&1 </dev/null &

DISPLAY=:1 PATH="/usr/local/bin:/usr/bin:/bin" BROWSER="/usr/local/bin/xdg-open" \
  setsid dbus-run-session -- "$APP_DIR/antigravity" --no-sandbox --no-zygote --disable-gpu \
  >"$LOG_DIR/antigravity.log" 2>&1 </dev/null &

echo "Open in Chrome: http://127.0.0.1:6080/vnc.html?autoconnect=true&resize=scale"
```

Create **`~/apps/antigravity-headless.sh`** (daily lightweight Remote Control mode):

```bash
#!/usr/bin/env bash
set -euo pipefail
APP_DIR="$HOME/apps/antigravity"
LOG_DIR="$HOME/apps/logs"
LOG_FILE="$LOG_DIR/antigravity-headless.log"
mkdir -p "$LOG_DIR"

"$HOME/apps/antigravity-stop.sh" >/dev/null 2>&1 || true
[ -d /tmp/.X11-unix ] || (sudo mkdir -p /tmp/.X11-unix && sudo chmod 1777 /tmp/.X11-unix)

PATH="/usr/local/bin:/usr/bin:/bin" BROWSER="/usr/local/bin/xdg-open" \
setsid bash -c '
  xvfb-run -a -s "-screen 0 1280x800x24" \
    dbus-run-session -- "$HOME/apps/antigravity/antigravity" \
    --no-sandbox --no-zygote --disable-gpu --disable-logging --log-level=3 2>&1 \
  | python3 "$HOME/apps/log-cap.py" "$HOME/apps/logs/antigravity-headless.log" 52428800
' </dev/null >/dev/null 2>&1 &

echo "Headless Antigravity running -> https://antigravity.google.com/remote"
```

Make all scripts executable:

```bash
chmod +x ~/apps/log-cap.py ~/apps/antigravity-*.sh
```

### Step 4 — One-Time Sign-In & Enable Remote Control

Start the temporary noVNC session and launch it directly in Android Chrome:

```bash
~/apps/antigravity-novnc.sh
bro-open "http://127.0.0.1:6080/vnc.html?autoconnect=true&resize=scale"
```

1. Tap **Sign in** inside the Antigravity window—Android Chrome opens Google OAuth and redirects back automatically (if you tap **Copy link**, `antigravity-clip-sync` copies it straight to your Android clipboard too).
2. Once signed in, you'll see the full Antigravity Desktop UI running locally on your tablet:

![Live screenshot of Google Antigravity Desktop App v2.39.0 running natively on Lenovo XT2571-1 inside BroCode Linux](./images/antigravity-live-screenshot.png)

3. Click **Settings** (bottom-left) → **Application** → toggle **Enable Remote Control** **On** (optionally rename the auto-generated device hostname like `localhost-drifting-flare`).

### Step 5 — Switch to Headless Mode & Use Chrome Natively

Stop VNC and launch pure headless mode:

```bash
~/apps/antigravity-headless.sh
```

Confirm the Remote Control relay connected cleanly:

```bash
grep -i 'RemoteControl' ~/.config/Antigravity/logs/language_server.log | tail -n 4
```

Look for `RemoteControlEnabled value: true` and `Resolved proxyServerURL: "jetski-webchannel.googleapis.com:443"`.

Now open **[https://antigravity.google.com/remote](https://antigravity.google.com/remote)** in Android Chrome, sign in with the same Google Account, and pick your device in the switcher. Tap Chrome's menu → **Add to Home screen** to launch it like a native Android app with push notifications!

---

## "This Computer" vs. "Antigravity Remote" (Cloud)

![Comparison between This Computer local BroCode tablet runtime and Antigravity Remote cloud VM](./images/local-vs-cloud.jpg)

| Runtime | Where It Runs | Best For |
| --- | --- | --- |
| **This Computer** (`localhost-drifting-flare`) | Locally inside **BroCode Linux on your tablet** | Processing `/sdcard` videos & audio (`bro-setup-storage`), local repos, builds, and `bro-*` hardware control (run `bro-wake-lock` to stay awake with the screen off) |
| **Antigravity Remote** (Cloud) | Isolated **Google-managed cloud VM** | GitHub PRs, background cloud tasks, and zero tablet battery/RAM use |

---

## Real Measured Footprint & Local Media Workflow

Measured live via `/proc` on our **Lenovo XT2571-1** (11 GiB RAM) in headless mode:

| Process Group | Live Memory (RSS) | Notes |
| --- | --- | --- |
| `language_server` | ~258 MB | Core agent + Remote Control tunnel |
| Electron (`antigravity` main + renderers, `--no-zygote`) | ~1.0 GB RSS | ~700–900 MB unique RAM; zero zygote CPU spin |
| `Xvfb` | **15.6 MB** | Virtual in-memory display |
| Headless log (`antigravity-headless.log`) | **1.7 KB** | Flat, zero spam, hard-capped at 50 MB |

> **Even lighter tip:** If you only need CLI-level Remote Control without Electron/Xvfb RAM, run `agy --remote-control` directly in BroCode Linux and connect at [antigravity.google.com/remote](https://antigravity.google.com/remote).

**Zero-transfer media workflow:** Run `bro-setup-storage` once to expose Android's `/sdcard` at `~/storage/*`, open your `antigravity.google.com/remote` home-screen app, select **This Computer**, and let Antigravity trim videos with `ffmpeg`, transcribe audio, edit scripts, or publish posts—entirely on your tablet.
