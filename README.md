# Ahmed Zahid Çelik

**Systems, OS Internals & Interactive Engineering**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmedcelik-0a66c2?logo=linkedin&logoColor=white)](https://linkedin.com/in/ahmedcelik)
[![GitHub](https://img.shields.io/badge/GitHub-ahmedcelik-24292e?logo=github&logoColor=white)](https://github.com/ahmedcelik)

---

### 📌 [About Me](https://ahmedcelik.github.io/ahmedcelik/)

I focus on **systems engineering, OS internals, and hardware-near software**. My work revolves around compartmentalization, rapid recoverability, deterministic design, and exploring lower-level system boundaries—ranging from layered native-boot operating system workflows to reverse-engineering wireless peripheral protocols.

---

### 🚀 Projects

#### [Austenite](https://github.com/ahmedcelik/austenite)
*Layered Native Boot VHDX Workstation Framework for Windows*
- Framework enabling Windows native boot from layered A/B differencing VHDX slots (`Base.vhdx` + `Child_A.vhdx` / `Child_B.vhdx`) using UEFI BCD `[locate]` entries and deterministic GUIDs.
- Automated offline WinRE RAM-disk hooks (`Commit`, `Rollback`, and `Expand`) with zero host contamination and deterministic partition pinning via offline `MountedDevices` tuning.
- Modular VHDX container orchestration (`daily`, `dev`, `work`, and ReFS storage) with zero-delay boot-mount tasks and tiered Windows Explorer context menus delegating non-critical container management to fixed `SYSTEM` tasks.
- **Engineering Focus:** Operational resilience, reproducible workstation state, and rapid local disaster recovery.

#### [Lory](https://github.com/ahmedcelik/Lory)
*Cross-Platform, Zero-Install WebHID Keyboard Driver Host & RGB Studio*
- Vendor-agnostic WebHID keyboard configuration host and RGB studio ([Live Demo](https://ahmedcelik.github.io/Lory/)) built as a lightweight, cross-platform alternative to proprietary OEM software.
- Extensible "Bring Your Own Driver" plugin architecture (`window.KeyForge`) with dynamic local and remote driver loading, standard physical layouts (100%–60%, Numpad), and an integrated virtual simulator.

#### [Lory-Drivers](https://github.com/ahmedcelik/Lory-Drivers)
*Reverse-Engineered Wireless Peripheral Protocols*
- Standalone reverse-engineered driver for the **AULA F99 Pro** operating over a 2.4 GHz wireless dongle (`VID 0x3554 / PID 0xFA09`).
- Features 14 onboard lighting modes, per-key RGB painting (`SetGame`), hardware telemetry readback, and zero-Flash-wear real-time RAM streaming with `>= 15 ms` RF pacing for audio visualizers.

---

### 🛠️ Languages & Technical Focus

- **Languages:** Python, C#, C, C++, Java
- **Core Focus:** Windows Internals (VHDX, WinRE, BCD, Win32 P/Invoke, WMI), Linux Administration, WebHID & Hardware Protocols, Resilient Systems Architecture

---

### 📬 Connect

- **LinkedIn:** [linkedin.com/in/ahmedcelik](https://linkedin.com/in/ahmedcelik)
- **GitHub:** [github.com/ahmedcelik](https://github.com/ahmedcelik)
