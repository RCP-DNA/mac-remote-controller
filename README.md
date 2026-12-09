# iPhone Mac Remote Controller

> **Working title:** iPhone Mac Remote Controller. The app has no final product name yet.

Turn your iPhone into a wireless trackpad and keyboard for your Mac, with no cable, no cloud, and no account.

This repository is a **showcase only**: an overview of what the app does and how it fits together. **The app's source code is not public.**

## What it does

- **Trackpad surface** – move the pointer, tap to click, drag, and scroll by touching the iPhone screen.
- **Mouse buttons** – on-screen left and right buttons for precise clicking and dragging.
- **Keyboard** – a compact on-screen key area with modifiers, symbols, and function keys, so you can type on the Mac without leaving the iPhone.
- **Dictation** – start and stop dictation on the Mac from the iPhone.
- **Connection feedback** – the iPhone shows signal strength and response delay, so you can tell when a link is weak.
- **Safe first-time pairing** – the first connection asks you to confirm matching numbers on both devices before anything is accepted.
- **Made for the couch** – designed to stay connected and keep a drag going from a few meters away, not only at arm's length.
- Developed left-handed first, with a switchable layout for right-handed use.

## How it fits together

```mermaid
flowchart LR
    subgraph Phone["iPhone app"]
        T["Touch surface and keys"]
        E["Input encoding"]
        T --> E
    end
    subgraph Link["Local wireless link"]
        L["Paired, encrypted, no cloud"]
    end
    subgraph Mac["Mac companion app"]
        D["Decoding and validation"]
        I["Input injection (system pointer and keyboard events)"]
        D --> I
    end
    E --> L --> D
    I --> OS["macOS apps"]
```

1. The **iPhone app** turns touches and key presses into compact input events.
2. A **local wireless link** carries them to the Mac. Devices are paired once, and nothing leaves your local environment.
3. The **Mac companion app** validates the events and replays them as ordinary pointer and keyboard input, using the macOS Accessibility permission you grant.

## Tech stack (high level)

- Swift for both apps; SwiftUI/UIKit on iPhone, SwiftUI/AppKit on Mac
- A small shared Swift package for the input event format
- Apple's native Bluetooth, local-network, and Quartz event frameworks
- Requires iOS 16+ and macOS 13+

## Development context

This project is part of a broader, AI-assisted development practice that spans both software and hardware. The iOS and Mac apps were built with Grok Build orchestrating Xcode. The same Grok Build workflow is also used to develop firmware for BLE microcontroller boards, for an in-progress handheld electronics device that controls the iPhone app over BLE.

## Status

- **In development.** Not yet on the App Store or TestFlight.
- Being tuned on real devices for latency and for how natural the touch handling feels.
- Display language: English first; Japanese and other languages are planned.

## Screenshots

| Right-handed layout | Left-handed layout |
|:---:|:---:|
| ![Main control screen in the right-handed layout, with the dictation button and scroll bar on the right and the side drawer tab on the left](screenshots/controller-right-handed.png) | ![Main control screen in the left-handed layout, with the dictation button and scroll bar on the left and the side drawer tab on the right](screenshots/controller-left-handed.png) |

The layout mirrors when you switch Hand between L and R.

### Shortcut keys

![Shortcut keys panel with punctuation keys, Space, parentheses, and a grid of Command shortcuts such as Command+Q, Command+C, and Command+V, in the left-handed layout, with Swipe right to close at the bottom](screenshots/shortcut-keys.png)

### Snap settings

![Snap settings with Strength and Distance selectors from 1 to 5, a Follow speed toggle, and a toggle to skip the top-left corner near buttons](screenshots/snap-settings.png)

Pointer snapping has adjustable strength and distance, and it can follow the pointer's speed.

<!--
Placeholders: uncomment once the files are added to screenshots/.

| iPhone trackpad | Pairing | Mac companion |
|:---:|:---:|:---:|
| ![iPhone trackpad screen with the touch surface and on-screen mouse buttons](screenshots/trackpad.png) | ![Pairing confirmation screen showing the numbers to compare on the iPhone and the Mac](screenshots/pairing.png) | ![Mac companion app showing the connection status with the iPhone](screenshots/mac-companion.png) |

**Demo video:** [Watch the demo](screenshots/demo.mp4)
-->

## Source availability

The source code for the iPhone and Mac apps is **not public** and is not part of this repository. This repository contains documentation only, released under the MIT License (see `LICENSE`).

## Author

[RCP-DNA](https://github.com/RCP-DNA): AI developer tools, MCP servers, and electronic device R&D / hardware prototyping. Tokyo, Japan.
