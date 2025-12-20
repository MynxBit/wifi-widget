# Widget System

A lightweight, modular desktop widget system for Windows built with Tauri (Rust + Web UI).

## Features

- 🔌 **Plugin Architecture** – Add widgets without modifying core
- 🎨 **Glassmorphism UI** – Modern, translucent dark theme
- ⚡ **Lightweight** – ~35 MB RAM, 0.1% CPU idle
- 🛠️ **Configurable** – Per-widget settings (limits, alerts)
- 📦 **Easy Install** – Single .exe installer with auto-start

## Widgets (Planned)

- **WiFi Monitor** – Speed, daily/monthly usage, limits
- **CPU Usage** – (Future)
- **Memory Monitor** – (Future)
- **Battery Status** – (Future)

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML/CSS/JS (WebView2) |
| Backend | Rust (Tauri) |
| Installer | NSIS |
| Storage | JSON config files |

## Project Standards

This project follows:
- [`coding_standards.md`](./coding_standards.md) – v1.2
- [`project_planning_template.md`](./project_planning_template.md) – v1.2

## Getting Started

```bash
# Install dependencies
npm install

# Development
npm run tauri dev

# Build
npm run tauri build
```

## License

MIT
