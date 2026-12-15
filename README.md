[![Donate](https://img.shields.io/badge/-%E2%99%A5%20Donate-%23ff69b4)](https://hmlendea.go.ro/funding)
[![Latest Release](https://img.shields.io/github/v/release/hmlendea/gfn-electron)](https://github.com/hmlendea/gfn-electron/releases/latest)
[![Build Status](https://github.com/hmlendea/gfn-electron/actions/workflows/node.js.yml/badge.svg)](https://github.com/hmlendea/gfn-electron/actions/workflows/node.js.yml)
[![Security Scan](https://github.com/hmlendea/gfn-electron/actions/workflows/security.yml/badge.svg)](https://github.com/hmlendea/gfn-electron/actions/workflows/security.yml)
[![License](https://img.shields.io/github/license/hmlendea/gfn-electron)](https://github.com/hmlendea/gfn-electron/blob/master/LICENSE.md)

# GFN Electron

Unofficial desktop client for Nvidia GeForce NOW on Linux, delivering a native Electron-based experience with Wayland support, Steam Deck integration, and optional Discord rich presence.

![Preview screenshot](screenshot.png)

## 📑 Table of Contents

- [Disclaimers](#-disclaimers)
- [Capabilities](#-capabilities)
- [Usage](#-usage)
- [Known Limitations](#-known-limitations)
- [System Requirements](#-system-requirements)
- [Installation](#-installation)
- [Development](#-development)
- [GitHub Actions](#-github-actions)
- [Project Structure](#-project-structure)
- [Documentation](#-documentation)
- [Architecture](#architecture)
- [Contributing](#-contributing)
- [Security](#-security)
- [Privacy](#-privacy)
- [Support](#-support)
- [Project Engagement](#-project-engagement)
- [License](#-license)

## ⚖️ Disclaimers

### Affiliation

This project and its contributors are not affiliated with Nvidia, nor with the GeForce NOW product. This repository does not include Nvidia or GeForce NOW software. It provides an Electron wrapper that loads the official GeForce NOW web application.

### Expectations

This is a free and open-source project maintained by volunteers. Contributions occur as contributor availability permits.

## ✨ Capabilities

- Native Wayland support with compositor-aware behaviour
- Steam Deck integration with automatic fullscreen and virtual keyboard overlay
- Discord rich presence integration (optional)
- Hardware-accelerated video pipeline using VA-API and GPU rendering flags
- GPU crash fallback strategy for rendering stability
- Keyboard shortcuts for fullscreen, navigation, and developer tooling
- Direct game launch via CMS identifier
- Stream quality override for resolution and refresh rate reporting

## 🚀 Usage

Launch the client from a terminal:

```bash
npm start
```

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `F11` / `Super+F` | Toggle fullscreen |
| `Alt+Home` | Navigate to the home page |
| `Alt+F4` | Exit the application |
| `Ctrl+Shift+I` | Toggle developer tools |
| `Ctrl+Shift+P` | Create a desktop shortcut for the active game |

### Command-line Arguments and Environment Variables

| Argument | Environment Variable | Description |
|---|---|---|
| `--direct-start <cmsId>` | `GFN_DIRECT_START_ID=<cmsId>` | Launch directly into a game by CMS identifier |
| `--disable-rpc` | `GFN_DISABLE_RPC=1` | Disable Discord rich presence |
| - | `GFN_ENABLE_EXPERIMENTAL_GPU_FLAGS=1` | Re-enable aggressive GPU flags for experimentation |
| - | `GFN_RESOLUTION_WIDTH=<px>` | Override reported stream width |
| - | `GFN_RESOLUTION_HEIGHT=<px>` | Override reported stream height |
| - | `GFN_REFRESH_RATE=<hz>` | Override reported stream refresh rate |

### More Documentation

- [Basic usage](https://github.com/hmlendea/gfn-electron/wiki/Basic-usage)
- [Integrations](https://github.com/hmlendea/gfn-electron/wiki/Integrations)
- [Troubleshooting](https://github.com/hmlendea/gfn-electron/wiki/Troubleshooting)

## ⚠️ Known Limitations

- Application behaviour depends on the current GeForce NOW web interface and can change when upstream web functionality changes.
- Manual installation packages receive less maintainer support than the Flatpak distribution.

## 🖥️ System Requirements

- **OS:** Linux
- **Runtime:** Node.js 22.12.0 or later
- **Graphics:** GPU drivers with WebGL and hardware video decode support are recommended

## 📦 Installation

[![Obtain it from FlatHub](https://raw.githubusercontent.com/hmlendea/readme-assets/master/badges/stores/flathub.png)](https://flathub.org/apps/details/io.github.hmlendea.geforcenow-electron)
[![Obtain it from AUR](https://raw.githubusercontent.com/hmlendea/readme-assets/master/install_from_aur.png)](https://aur.archlinux.org/packages/geforcenow-electron)
[![Obtain it from GitHub](https://raw.githubusercontent.com/hmlendea/readme-assets/master/badges/stores/github.png)](https://github.com/hmlendea/gfn-electron/releases)

### CLI Installation

```bash
flatpak install flathub io.github.hmlendea.geforcenow-electron
```

or, for Arch Linux users via AUR:

```bash
paru -S geforcenow-electron
```

or, if you use `yay`:

```bash
yay -S geforcenow-electron
```

## 🛠️ Development

### Requirements

- [Node.js 22+](https://nodejs.org/)
- [npm](https://www.npmjs.com/)

### Setup

```bash
npm install
```

### Build

```bash
npm run build
```

### Run

```bash
npm start
```

### Dependencies

| Package | Purpose |
|---------|---------|
| `discord-rich-presence` | Discord RPC integration |
| `electron-localshortcut` | Application-local keyboard shortcuts |
| `electron-updater` | Automatic application updates |
| `find-process` | Process discovery for integration logic |

## ⚙️ GitHub Actions

| Workflow | Purpose | What it does |
|----------|---------|--------------|
| [ Node.js CI ](https://github.com/hmlendea/gfn-electron/blob/master/.github/workflows/node.js.yml) | Install locked dependencies and package the application | Runs on pushes to and pull requests against `master`; sets up Node.js 22 with npm caching, installs with `npm ci`, and builds with `npm run build` |
| [ GitHub Release ](https://github.com/hmlendea/gfn-electron/blob/master/.github/workflows/github-release.yml) | Build and publish release artefacts | Runs on published releases; sets up Node.js 22 with npm caching, installs with `npm ci`, builds with `npm run build`, and publishes the Linux ZIP and AppImage artefacts with `softprops/action-gh-release` |
| [ Security ](https://github.com/hmlendea/gfn-electron/blob/master/.github/workflows/security.yml) | Static security analysis and vulnerable package detection | Runs on pushes to and pull requests against `master` and on a weekly schedule; sets up Node.js 22, installs with `npm ci`, checks for vulnerable packages with `npm audit`, and analyses JavaScript and TypeScript with CodeQL |
| [ Release ](https://github.com/hmlendea/gfn-electron/blob/master/.github/workflows/release.yml) | Build and publish | Runs on pushes of `v*` tags; sets up Node.js 22 with npm caching, installs with `npm ci`, and builds and publishes with `npm run build` |

## 🗂️ Project Structure

The key directories and files are:

| Path | Purpose |
|------|---------|
| `scripts/main.js` | Electron main-process lifecycle, window initialisation, and runtime flags |
| `scripts/preload.js` | Preload entry point; the page compatibility script is installed by the main process |
| `scripts/renderer.js` | Reserved renderer module; the hosted GeForce NOW page owns the UI |
| `scripts/rpc.js` | Discord rich presence integration |
| `scripts/windowManager.js` | Window creation and management logic |
| `com.github.hmlendea.geforcenow-electron.desktop` | Desktop entry metadata |

## 📚 Documentation

Full documentation is available in the project Wiki:

- [Basic usage](https://github.com/hmlendea/gfn-electron/wiki/Basic-usage)
- [Integrations](https://github.com/hmlendea/gfn-electron/wiki/Integrations)
- [Troubleshooting](https://github.com/hmlendea/gfn-electron/wiki/Troubleshooting)

## 🏗️ Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for a structural synopsis and component interactions.

## 🤝 Contributing

You are welcome to submit any suggestion, feedback, or modification to this project.

When doing so, please:
- Maintain cross-platform compatibility
- Submit focused pull requests that conform to the existing code style
- Maintain your branch synchronised with `master`
- Revise the documentation when functionality changes
- Properly test all modifications, including edge cases and error conditions
- Raise a new [issue](https://github.com/hmlendea/gfn-electron/issues) for problems or suggestions

See the [contributing guidelines](./CONTRIBUTING.md) for details on how to report issues, suggest enhancements, and submit changes.

## 🔒 Security

For information on reporting security vulnerabilities, see [SECURITY.md](./SECURITY.md).

## 🛡️ Privacy

For information on how this application handles personal data, see [PRIVACY.md](./PRIVACY.md).

## 💬 Support

For support, please [open an issue](https://github.com/hmlendea/gfn-electron/issues).

## 💝 Project Engagement

Discovered a problem or have a suggestion? [Open an issue](https://github.com/hmlendea/gfn-electron/issues)!

If you find this project useful, consider [funding it](https://hmlendea.go.ro/funding) or starring ⭐️ it on GitHub!

[![Donate](https://raw.githubusercontent.com/hmlendea/readme-assets/master/donate_generic.png)](https://hmlendea.go.ro/funding)

## 📄 License

This project is being distributed under the `GNU General Public License v3.0` or later.
See [LICENSE.md](./LICENSE.md) for details.