# 🔭 SystemScope — Real-Time Device & Internet Analyzer

A **premium futuristic web dashboard** that gives you real-time insights about your internet connection, device performance, battery status, network details, and security posture — all inside your browser.

---

## 🚀 Quick Start

```bash
cd systemscope
npm install
npm run dev
```

Open **http://localhost:3000** in your browser.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| ⚡ Internet Speed Test | Real download/upload via Cloudflare endpoints with animated speedometers and live chart |
| 🖥️ Device Information | OS, browser, resolution, CPU cores, language, timezone |
| 🔋 Battery Status | Level, charging state, estimated time (Battery API) |
| 📊 Performance Monitor | CPU approximation, JS memory usage, FPS counter, live graph |
| 🌐 Network Details | Connection type, effective speed, RTT, public IP address |
| 🛡️ Security Insight | HTTPS check, DNT status, WebAuthn, privacy tips |
| 🌌 3D Background | Three.js particle system with interactive mouse tracking |
| 🌙☀️ Dark / Light Mode | Full theme toggle with localStorage persistence |
| 🔊 Sound Effects | Web Audio API click, success, and scan sounds |
| 📱 Fully Responsive | Mobile, tablet, desktop, 4K displays |

---

## 🧠 Browser Limitations (Important)

### Why you can't get full CPU / RAM data in a browser

Browsers run JavaScript in a **sandboxed environment** and deliberately **restrict access to system-level APIs** for security and privacy reasons.

| Data | Browser Reality |
|------|----------------|
| **CPU Usage** | No direct API. SystemScope approximates via JavaScript busy-loop timing and `performance.now()`. Not accurate like Task Manager. |
| **RAM / Memory** | `performance.memory` (Chrome/Edge only) exposes *JS heap* usage, NOT total system RAM. Other browsers return `undefined`. |
| **GPU Info** | Only renderer string via WebGL is available (`RENDERER` extension). No utilization. |
| **Disk I/O** | Not accessible from browser JavaScript. |
| **Network Interfaces** | Only connection type/quality via Navigator Connection API (limited support). |
| **Processes** | Not accessible. |

### What IS accessible natively

- ✅ `Navigator.getBattery()` — battery level, charging state
- ✅ `Navigator.connection` — network type, downlink, RTT (Chrome/Edge)
- ✅ `Screen` API — resolution, color depth, pixel ratio
- ✅ `performance.memory` — JS heap (Chrome/Edge only)
- ✅ `navigator.hardwareConcurrency` — number of logical CPU cores
- ✅ `navigator.userAgent` — browser and OS detection

---

## 🖥️ Extending to Electron (Full System Access)

To get **true CPU usage, full RAM stats, disk info, and process lists**, you need to wrap this app in **Electron** and use Node.js native modules.

### How to Electronify SystemScope

1. **Install Electron**
   ```bash
   npm install --save-dev electron electron-builder
   npm install systeminformation
   ```

2. **Create `electron/main.js`**
   ```js
   const { app, BrowserWindow, ipcMain } = require('electron');
   const si = require('systeminformation');

   app.whenReady().then(() => {
     const win = new BrowserWindow({
       width: 1440,
       height: 900,
       webPreferences: { preload: path.join(__dirname, 'preload.js'), contextIsolation: true }
     });
     win.loadURL('http://localhost:3000'); // or loadFile for production
   });

   // Expose real system info via IPC
   ipcMain.handle('get-cpu', async () => si.currentLoad());
   ipcMain.handle('get-mem', async () => si.mem());
   ipcMain.handle('get-disk', async () => si.fsSize());
   ipcMain.handle('get-network', async () => si.networkStats());
   ```

3. **In your Next.js component**, call via IPC:
   ```js
   const cpuData = await window.electronAPI.getCpu();
   ```

4. **Benefits with Electron:**
   - Real CPU utilization per core
   - Total RAM + free/used breakdown
   - Disk usage per partition
   - Active network interface speeds
   - Running process list
   - Battery detailed info
   - GPU info via systeminformation

### Recommended Library: `systeminformation`
```
npm install systeminformation
```
Supports Windows, macOS, Linux with a unified API.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| 3D Engine | Three.js (custom WebGL canvas) |
| Animations | Framer Motion |
| Styling | Tailwind CSS v4 + CSS Variables |
| Charts | Recharts |
| Speed Test | Cloudflare speed.cloudflare.com + fallback simulation |
| Sounds | Web Audio API (no external libs) |
| IP Detection | ipify.org public API |
| Fonts | Google Fonts (Outfit, Space Grotesk, JetBrains Mono) |

---

## 📁 Project Structure

```
systemscope/
├── app/
│   ├── layout.tsx          # Root layout + SEO metadata
│   ├── page.tsx            # Main dashboard page
│   └── globals.css         # Design system (CSS variables, animations)
├── components/
│   ├── three/
│   │   └── ThreeBackground.tsx   # 3D particle + geometry scene
│   ├── dashboard/
│   │   ├── Header.tsx            # Navigation + theme/sound toggles
│   │   ├── SpeedTestPanel.tsx    # Speed test with speedometers + chart
│   │   ├── DevicePanel.tsx       # Device information cards
│   │   ├── BatteryPanel.tsx      # Battery level + status
│   │   ├── PerformancePanel.tsx  # CPU/memory/FPS gauges
│   │   ├── NetworkPanel.tsx      # Network type + IP + signal
│   │   └── SecurityPanel.tsx     # Security checks + tips
│   └── ui/
│       ├── Speedometer.tsx       # SVG half-circle speedometer
│       ├── GaugeRing.tsx         # Circular gauge ring
│       └── StatCard.tsx          # Reusable info card
├── hooks/
│   ├── useBattery.ts       # Battery API hook
│   ├── usePerformance.ts   # CPU/memory/FPS hook
│   └── useNetwork.ts       # Network info hook
└── lib/
    ├── speedtest.ts        # Speed test engine
    ├── device.ts           # Device/security info utilities
    └── sounds.ts           # Web Audio sound effects
```

---

## 🌐 Speed Test Methodology

1. **Ping** — 5 HEAD requests to Cloudflare trace endpoint, timing each round-trip
2. **Download** — Fetches 1MB chunks from `speed.cloudflare.com/__down` repeatedly for ~8 seconds, calculating live Mbps
3. **Upload** — POSTs 500KB random data blobs to `speed.cloudflare.com/__up` for ~6 seconds
4. **Fallback** — If network blocks those endpoints, uses `navigator.connection.downlink` with realistic noise simulation

---

## 🎨 Design System

- **Dark Mode**: Deep navy (`#050a14`) with neon cyan, purple, green, orange, pink accents
- **Light Mode**: Soft lavender (`#f0f4ff`) with deep purple/cyan accents
- **Glassmorphism**: `backdrop-filter: blur(20px)` cards with subtle translucency
- **Neon Glow**: SVG `feGaussianBlur` + CSS `text-shadow` + `box-shadow` for authentic cyberpunk feel
- **3D Parallax**: Three.js scene responds to mouse position

---

## 📄 License

MIT — Free to use, modify, and deploy.
