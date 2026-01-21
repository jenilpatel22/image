# 🖼️ Image Converter Pro v2.0

[![License: MIT](https://img.shields.io/badge/License-MIT-6366f1.svg)](https://opensource.org/licenses/MIT)
[![Version: 2.0.0](https://img.shields.io/badge/Version-2.0.0-a855f7.svg)](#)
[![JS: ES2024](https://img.shields.io/badge/JavaScript-ES2024-f7df1e.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Privacy: 100% Local](https://img.shields.io/badge/Privacy-100%25_Local-10b981.svg)](#)

**Studio-grade image processing, right in your browser. No uploads. No limits. Just precision.**

Image Converter Pro is a high-performance, privacy-focused media suite designed for creators, developers, and photographers. Effortlessly convert, resize, and optimize thousands of images simultaneously using a platform-native experience built for the modern web.

---

## 🚀 Key Innovation: Version 2.0 "Pro"

| Feature | Description |
| :--- | :--- |
| **🎨 Neural Glassmorphism** | A stunning high-contrast dark theme with 12px depth blurs and fluid micro-animations. |
| **📋 Universal Paste** | Instantly add images to your queue via `Ctrl+V` from web, apps, or screenshots. |
| **🎭 Production Presets** | One-click output for iOS/Android Icons, Favicons, and Social Media profiles. |
| **📽️ Precision Compare** | Side-by-side binary comparison with real-time compression ratio analytics. |
| **⌨️ Shortcut-First** | Designed for power users with a full suite of keyboard-driven commands. |
| **🛡️ Zero-Knowledge** | All processing is 100% client-side. Your data never leaves your local machine. |

---

## 🛠️ Performance Engine

### 🧩 Massive Format Support
The most versatile browser converter on the market.
- **Input/Output**: `PNG`, `JPG`, `WebP`, `AVIF`, `HEIC`, `ICO`, `SVG`, `BMP`, `TIFF`, and more.
- **DPI Scaling**: Maintain print-quality resolution during digital conversion.

### 🗜️ Smart Compression
- **Target Size Engine**: Uses binary search algorithms to hit exact file size requirements (e.g. "Under 100KB") without visual artifacting.
- **Auto-Sharpening**: Intelligent filtering for downscaled high-resolution imagery.

### 📐 Multi-Scale Batching
- Define **Custom Size Lists** and watch the engine generate 50+ variations for every single image you upload. Perfect for building asset packs.

---

## ⌨️ Power-User Shortcuts

Optimize your workflow with these native commands:

| Command | Action |
| :--- | :--- |
| `Ctrl + U` | Open File Browser |
| `Ctrl + V` | **Paste from Clipboard** |
| `Ctrl + Enter` | Start Batch Process All |
| `Ctrl + D` | Download All (ZIP/Individual) |
| `Ctrl + Z` | Clear Workspace |
| `Ctrl + H` | Toggle Shortcuts Panel |
| `Esc` | Close Preview / Modals |

---

## � Multi-Platform Ecosystem

- **Web Portal**: Run instantly via `index.html`. No dependencies.
- **Desktop Pro**: Standalone [Electron app](desktop-app/) for high-memory tasks.
- **Chrome Extension**: Injection-based conversion via right-click contextual menu.

---

## � Architecture

```bash
image-converter-pro/
├── core/             # Base processing logic (Shared)
├── assets/           # High-fidelity SVG icons and design tokens
├── desktop-app/      # Native Electron wrapper
├── chrome-extension/ # Browser-level native integration
└── index.html        # Main Entry Point
```

---

## 🚦 Quick Start

### Web Dashboard
1. Launch `index.html` in a modern browser (Chrome/Edge/Safari).
2. **Paste** or **Drop** your images.
3. Select an **Output Profile** (e.g., "WebP Optimized").
4. Hit **Process All** and download your high-speed ZIP.

### Desktop build
```bash
git clone https://github.com/username/image-converter-pro.git
cd image-converter-pro/desktop-app
npm install && npm start
```

---

## 🤝 Roadmap
- [ ] WebGPU-accelerated mass processing.
- [ ] Multi-image layer blending (Watermarking).
- [ ] Video-to-GIF / WebP Animation converter.

## 📄 License
This project is licensed under the **MIT License**. Use it, break it, build it better.

---
---
**Crafted with ❤️ by [Subhan Haider](https://github.com/Subhan-Haider)**

