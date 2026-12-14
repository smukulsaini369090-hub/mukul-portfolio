# Mukul Saini — Spatial 3D Engineering Portfolio

Interactive Spatial 3D engineering portfolio showcasing real-time Voice OS architecture, privacy-first Android RPA, local-first GPU video pipelines, and offline-resilient civic PWAs inside a zero-build static edge deployment.

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-mukul--portfolio--ruddy.vercel.app-0A84FF?style=for-the-badge&logo=vercel&logoColor=white)](https://mukul-portfolio-ruddy.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-buildwithmukul-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/buildwithmukul)
[![GitHub](https://img.shields.io/badge/GitHub-smukulsaini369090--hub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/smukulsaini369090-hub)

---

## Project Overview

This repository powers the live production website at [`mukul-portfolio-ruddy.vercel.app`](https://mukul-portfolio-ruddy.vercel.app). Rather than shipping a heavy multi-bundle build pipeline, the production bundle delivers a single self-contained HTML5 document combining hardware-accelerated **Three.js (`r128`)** spatial 3D rendering, GPU-composited glassmorphism (`Tailwind CSS 3.4.17`), live GitHub Releases API hydration, an interactive Control Center (`Dark`/`Light` modes, `Sapphire`/`Cyan`/`Violet` accents, `Reduced Motion`, `3D Quality`, Web Audio haptics), and locked Vercel HTTP security headers.

### Highlighted Flagship Systems
| System | Focus | Live Portal & Repo |
| :--- | :--- | :--- |
| **OMNI-VOICE (`v2.7.1`)** | Sub-800ms Voice OS & 21+5 MCP Mesh | [Portal](https://omni-voice-seven.vercel.app/) · [GitHub](https://github.com/smukulsaini369090-hub/OMNI-VOICE) |
| **JARVIS / MAX AI (`v1.0.6`)** | Android 10+ Accessibility RPA & PII Masking | [Portal](https://jarvis-maxai.vercel.app) · [GitHub](https://github.com/smukulsaini369090-hub/JARVIS) |
| **ViceClip Studio (`v1.2.0`)** | 60fps 9:16 NVENC AI Video Clipper (6 GB VRAM) | [Portal](https://viceclip-studio.vercel.app) · [GitHub](https://github.com/smukulsaini369090-hub/viceclip-studio) |
| **LokSaathi (लोकसाथी)** | 519-Scheme Offline-First Civic PWA | [Live App](https://lok-saathi.vercel.app) · [GitHub](https://github.com/smukulsaini369090-hub/LokSaathi) |

---

## Architecture & Directory Tree

```text
mukul-portfolio/
├── index.html      # Self-contained spatial 3D UI, CSS tokens, Three.js r128 stage, Control Center & GitHub Release hydrator
├── vercel.json     # Production edge HTTP security headers (strict CSP, HSTS, X-Frame-Options, Permissions-Policy)
├── README.md       # Human and AI setup/architecture documentation
├── llms.txt        # llmstxt.org machine-readable repository context for AI assistants
└── .gitignore      # Excludes local env secrets, OS artifacts, and editor caches
```

### Runtime Flow
1. **3D Spatial Backdrop (`initThreeJS`, `apply3DQuality`, `animate`):** Initializes a WebGL particle/geometry scene tied to user quality settings (`setQuality`), theme state (`update3DTheme`), wireframe inspection (`toggleWireframe`), and reduced-motion accessibility (`toggleReducedMotion`).
2. **Control Center & Token System (`toggleTheme`, `setAccent`, `playHaptic`):** Switches root CSS custom properties in real time and synthesizes subtle click feedback via browser Web Audio when haptics are toggled on.
3. **Live Release Telemetry (`hydrateLiveReleases`):** Calls the public GitHub Releases REST API (`https://api.github.com/repos/smukulsaini369090-hub/<repo>/releases?per_page=20`) within the `vercel.json` CSP allowlist (`connect-src 'self' https://api.github.com`) to display current release sizes and tags dynamically.

---

## Prerequisites

- **For running locally:** Any modern browser with WebGL enabled (`Chrome`, `Edge`, `Firefox`, `Safari`), plus **Node.js 18+** or **Python 3.9+** to serve static files over HTTP.
- **For deploying (optional):** [Vercel CLI](https://vercel.com/docs/cli) (`npm i -g vercel`).
- **API keys required:** **None** (`0` secrets or `.env` variables required).

---

## Step-by-Step OS Setup Guide

### Windows (PowerShell)
```powershell
git clone https://github.com/smukulsaini369090-hub/mukul-portfolio.git
cd mukul-portfolio

# Option A: Serve with Node.js (recommended)
npx serve .

# Option B: Serve with Python (built-in HTTP server)
python -m http.server 8080
```
Open `http://localhost:3000` (for `npx serve`) or `http://localhost:8080` (for Python) in your browser.

### Linux / macOS (Bash / Zsh)
```bash
git clone https://github.com/smukulsaini369090-hub/mukul-portfolio.git
cd mukul-portfolio

# Option A: Serve with Node.js
npx serve .

# Option B: Serve with Python 3
python3 -m http.server 8080
```
Open `http://localhost:3000` (Node) or `http://localhost:8080` (Python) in your browser.

---

## Configuration & Usage

- **Environment Variables:** None required. No `.env` file needs to be created.
- **Security Headers (`vercel.json`):** Enforces `Content-Security-Policy` allowing only `'self'`, Tailwind CDN (`https://cdn.tailwindcss.com`), Three.js CDN (`https://cdnjs.cloudflare.com`), and `https://api.github.com` fetches. `camera`, `microphone`, and `geolocation` permissions are explicitly disabled (`()`).
- **Deploying to Vercel:**
  ```bash
  vercel --prod
  ```

---

## Troubleshooting

- **GitHub release badges/sizes stop updating locally:** Unauthenticated requests to `https://api.github.com` are rate-limited to 60 requests/hour per IP. Wait for the hourly reset or verify network connectivity.
- **Blank 3D canvas or choppy frame rate:** Open the Control Center drawer and lower **3D Quality** (`setQuality`) or enable **Reduced Motion** (`toggleReducedMotion`), or check that hardware acceleration / WebGL is enabled in your browser settings.
- **CSP blocking newly added external CDN scripts:** If you add any external `<script>` or API endpoint to `index.html`, update the `Content-Security-Policy` header in `vercel.json` before redeploying to Vercel.
