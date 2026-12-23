# Killer Instinct Arcade PC — NoXeth Edition (v1.i)

Native static recompilation for **Windows x64** of *Killer Instinct* (Arcade L1.5D, 1994). Translates the original MIPS R4600 code and the DCS sound subsystem (ADSP-2105) directly into **C++20 + SDL2 + Dear ImGui**, achieving **true 60 FPS** without any external emulators.

> **Legal Disclaimer:** This repository and its releases do not contain or distribute any original ROMs, disk images (`.chd`), or proprietary game assets. You must provide your own legally dumped files (`kinst.zip` and `kinst.chd`) to run the executable.

---

## ✨ Features & Changelog (`v1.i`)

* **Native Windows x64 Core:** Standalone executable (`ki.exe`) compiled in C++20 featuring accurate `KinstBoard` hardware emulation (60 Hz VBLANK, IDE PIO controller, and 10 MHz DCS audio DSP).
* **Deterministic P2P Online Netplay (`F1`):**
  * Frame-by-frame lockstep synchronization over UDP (Winsock2) with packet redundancy and desync detection.
  * Room-code matchmaking system with a built-in **"Copy code"** button.
  * **On-Screen Privacy:** Automatically hides public IP addresses and ports on the UI, displaying only the NAT status.
  * Compatible with virtual LAN networks (such as Radmin VPN) and UDP relay tunnels.
* **Control Remapping Menu (`F5`):**
  * Dedicated graphical interface to bind **Keyboard** and **Gamepad** inputs (XInput / DirectInput via SDL2).
  * Persistent configuration automatically saved to `controls.cfg`.
* **Custom UI & HUD:**
  * Top status indicator (`OFFLINE [F1: Red | F5: Mapping]` / `ONLINE P1|P2 | Ping`).
  * Custom overlay windows with rounded neon borders and background artwork (`ART\net_bg.bmp`).

---

## 🎮 Hotkeys

| Key | Action |
| :--- | :--- |
| **`F1`** | Open / Close **P2P Netplay** menu (Host, Client, Room Code) |
| **`F5`** | Open / Close **Controls Mapping** menu (P1 / P2 bindings) |
| **`F3` / `F4`** | Decrease / Increase **Input Delay** during online matches |

---

## 🚀 How to Run

1. Download the latest release from the **Releases** section on the right.
2. Place your own original game files (`kinst.zip` and `kinst.chd`) in the designated folder alongside `ki.exe`.
3. Launch `ki.exe` (no installation or external console required).
4. Press **`F5`** to configure your controller or keyboard, and **`F1`** to play online.

---

## 🛠️ Tech Stack

* **Language:** C++20 (MSVC x64)
* **Graphics, Window & Input:** SDL2 + Dear ImGui
* **Audio:** ADSP-2105 Core (DCS Sound System)
* **Disk Image Support:** `libchdr` + `miniz`
* **Networking:** Winsock2 UDP (Deterministic Lockstep)

---

## 🗺️ Roadmap (Upcoming Updates)

- [ ] **Settings** menu with **16:9** widescreen mode, scaling options, and visual filters.
- [ ] **Live Spectator Mode** enabled automatically when P1 and P2 are active in a room.

---

## 👥 Credits

* **NoXeth Edition Development:** Gandaro & Nosewito
* **Network Testing & QA:** Juanes (Ecuador) & Juanes (Colombia)
