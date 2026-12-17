<div align="center">

<img src="snap/gui/crossdesk.png" alt="CrossDesk logo" width="128" />

# CrossDesk

**Share and control remote desktops.**

[![crossdesk](https://snapcraft.io/crossdesk/badge.svg)](https://snapcraft.io/crossdesk)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [CrossDesk](https://github.com/kunkundi/crossdesk), a remote desktop app for screen sharing, control, audio and file transfer.

</div>

---

## Getting Started

<a href="https://snapcraft.io/crossdesk"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install crossdesk
```

Open **CrossDesk** from the application menu. To share a Wayland desktop, approve the system prompt for screen sharing and input.

## Configure

Use CrossDesk settings to configure connections, file transfers and sharing. There are no `snap set` options.

| Optional access | Command |
| --- | --- |
| Capture host audio | `sudo snap connect crossdesk:audio-record` |
| Transfer files on removable storage | `sudo snap connect crossdesk:removable-media` |

## Limitations

- Run CrossDesk inside a desktop session. Wayland hosting requires a compositor with the ScreenCast and RemoteDesktop portals.
- Headless desktops, launch at login and pasting files through the system clipboard are unavailable. Use the session's file-transfer window.
- Updates come through the Snap Store. The snap uses the official Linux release packages.

## Build

```bash
git clone https://github.com/sidalit/crossdesk-snap.git
cd crossdesk-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/crossdesk-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/kunkundi/crossdesk/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/crossdesk-snap/blob/main/LICENSE).
