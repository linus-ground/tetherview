# Tetherview

Tetherview is a low-latency HDMI capture card viewer for macOS. Connect another Mac, an Apple TV, a game console, or any HDMI source to a USB capture card and watch it in a window on your Mac.

![Tetherview showing another computer's desktop](docs/screenshots/main.png)

This repository is used for distribution only. It contains no source code. Installers (DMG) are published under [Releases](https://github.com/linus-ground/tetherview/releases), and the website and update feed are served from [GitHub Pages](https://linus-ground.github.io/tetherview/).

## Requirements

- macOS 14 Sonoma or later
- A Mac with Apple silicon or an Intel processor
- A USB HDMI capture card that works as a standard UVC video device

## Installation

1. Download `Tetherview-x.y.z.dmg` from the [latest release](https://github.com/linus-ground/tetherview/releases/latest).
2. Open the disk image and drag Tetherview into the Applications folder.
3. Launch Tetherview from the Applications folder.
4. Allow camera access when asked. macOS treats a capture card as a camera, and its sound as a microphone. Tetherview never uses your Mac's own microphone.

## Features

- Low-latency video drawn with Metal. Tetherview always shows the newest frame and never queues old ones.
- Choice of resolution, frame rate, and pixel format from the modes the card offers. The default is the highest resolution at the highest frame rate.
- Automatic color range (Limited, Full, or Expand for limited-range RGB sources), remembered for each card.
- Sound from the capture card played through your Mac.
- Screenshots saved to `~/Documents/Screen Capture`.
- Your Mac's display stays awake while the video is visible.
- English and Korean interface.

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| ⌘S | Save a screenshot |
| ⌘R | Reconnect the stream |
| ⌘B | Swap red and blue, if a card delivers them exchanged |
| ⌘I | Show or hide statistics (frame rate, drops, latency, format) |
| ⌃⌘F | Enter or leave full screen (or double-click the video) |
| ⌘1 | Resize the window to the video's actual size |
| ⌘, | Open or close Settings |

## Updates

Tetherview checks for updates once a day using [Sparkle](https://sparkle-project.org). When a new version is available, Tetherview shows a prompt; choosing **Install Update** downloads, verifies, and installs it, then relaunches the app. To check manually, choose **Check for Updates…** from the Tetherview menu. Automatic checks can be turned off in Settings.

Settings are preserved across updates.

## License

Tetherview is distributed under the [PolyForm Perimeter License 1.0.0](LICENSE.md). You may use and share it for any purpose, including commercial use, except to provide others with a product that competes with Tetherview.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository contents

| Path | Description |
|------|-------------|
| `docs/index.html` | Website (GitHub Pages) |
| `docs/screenshots/` | Screenshot for the website. It is an illustration: the source screen shown inside the window is made up. |
| `docs/appcast.xml` | Update feed read by the app. Each release is signed with an EdDSA key, and the app installs only updates whose signature matches. |
| `LICENSE.md` | License |
| `THIRD-PARTY-NOTICES.md` | Third-party notices |
