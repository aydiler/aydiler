# Hi, I'm Ahmet

Systems & AI engineer based in Germany. I build production software in **Rust**, **Python**, and **TypeScript** -- from Linux kernel-level daemons to full-stack AI platforms.

M.Sc. Industrial Engineering @ FAU Erlangen-Nuremberg | [42 Berlin](https://42berlin.de/)

## What I Build

**Systems Programming (Rust)**
- [logiops-rs](https://github.com/aydiler/logiops-rs) -- Logitech device daemon via HID++ 2.0 protocol. Actor-based async architecture, egui GUI, D-Bus, udev hotplug. Published on [crates.io](https://crates.io/crates/logiops-daemon), [AUR](https://aur.archlinux.org/packages/logiops-rs), [Snap](https://snapcraft.io/logiops-rs).
- [kb-layout-daemon](https://github.com/aydiler/kb-layout-daemon) -- Auto-switch keyboard layout per physical keyboard. Grab mode via EVIOCGRAB, virtual keyboard with uinput, KDE Plasma widget. Published on [crates.io](https://crates.io/crates/kb-layout-daemon), [AUR](https://aur.archlinux.org/packages/kb-layout-daemon), [KDE Store](https://store.kde.org/p/2342747/).
- [md-viewer](https://github.com/aydiler/md-viewer) -- Lightweight markdown viewer for Linux with tabs, file explorer, and live reload. egui + vendored commonmark renderer.

**AI / RAG / Voice**
- **Online-Doku** -- Multi-tenant enterprise RAG platform. 3-tier hierarchical retrieval (LangGraph + Qdrant), GPT-5-nano routing, hybrid vector + BM42 search. Production deployment with real tenants.
- **Discord Phone Bridge** -- SaaS VoIP platform bridging Discord to PSTN. Rust native audio module (napi-rs), SIP/RTP protocol, real-time transcoding, Stripe billing, Next.js dashboard. Deployed on GCP.
- [egui-mcp](https://github.com/aydiler/egui-mcp) -- MCP server for E2E testing egui applications via AccessKit accessibility tree.

**Desktop Applications**
- [msigd-gui](https://github.com/aydiler/msigd-gui) -- MSI monitor control GUI. Tauri 2.0 + Svelte 5 + Playwright E2E tests. Published on [AUR](https://aur.archlinux.org/packages/msigd-gui), Snap, .deb.

**Robotics**
- **ROBI** -- DIY bimanual robot arms for fabric manipulation. Parametric CAD (build123d), MuJoCo/PyBullet simulation, URDF generation, 32 automated validation scripts. In development.

**Content Automation**
- **MangaScript** -- AI manga-to-video platform. Gemini API narration, multi-engine TTS, automated YouTube upload. 12 channels, 200+ videos.

## Tech

```
Languages    Rust, Python, TypeScript, C, C++, SQL
Systems      Tokio, evdev, uinput, hidapi, zbus, neli (nl80211)
AI/ML        LangChain, LangGraph, LightGBM, PyTorch, OpenAI, Gemini
Web          React, Next.js, Svelte, FastAPI, Node.js, Axum
Desktop      egui, Tauri 2.0, KDE/Qt
Data         PostgreSQL, MongoDB, Qdrant, Redis
Cloud        AWS, GCP, Docker, GitHub Actions
Protocols    D-Bus, HID++, MCP, SIP/RTP, WebSocket, nl80211
```

## Languages

German (native) | English (fluent) | Turkish (native)
