<p align="center">
  <img src="https://raw.githubusercontent.com/Hellz0wnzJ00/Hellz0wnzJ00/main/assets/hellz-banner.svg" alt="Hellz · Enter the Gate" width="100%">
</p>

<h1 align="center">HellzGate CYD</h1>
<p align="center"><strong>Your Gate. Your Control.</strong><br>Official touchscreen companion for the wired HellzGate C5 FullGate</p>

<p align="center">
  <img alt="ESP32 CYD" src="https://img.shields.io/badge/ESP32-CYD-ff2233?style=flat-square&labelColor=141419">
  <img alt="Control Panel 0.2 bench build" src="https://img.shields.io/badge/Control_Panel-0.2_BENCH-9c1429?style=flat-square&labelColor=141419">
  <img alt="Local Wi-Fi" src="https://img.shields.io/badge/Connection-LOCAL_Wi--Fi-33333d?style=flat-square&labelColor=141419">
</p>

<p align="center">
  <a href="https://github.com/Hellz0wnzJ00/hellzgate/blob/main/docs/cyd/README.md"><strong>Setup walkthrough</strong></a> ·
  <a href="https://github.com/Hellz0wnzJ00/hellzgate/raw/refs/heads/main/docs/cyd/HellzGate-CYD-User-Guide.pdf">Download PDF</a> ·
  <a href="#founders-edition">Founders Edition</a> ·
  <a href="https://github.com/Hellz0wnzJ00/hellzgate">Main project</a>
</p>

Turn a Cheap Yellow Display (CYD) into a dedicated touchscreen for your Gate. The panel connects directly to the M1 master over local Wi-Fi. You can leave your phone in your pocket once the panel is paired. M1 runs the survey and saves the logs to its own microSD card.

> [!IMPORTANT]
> **CYD display firmware only.** This repository currently contains documentation. There’s no firmware download here yet. The C5 master and node images belong on the Gate, never on the CYD.

## Build your own

Check the board label and both controllers before buying. Two displays can look identical and need different firmware.

| Part | Control Panel 0.2 target |
| --- | --- |
| Board | **ESP32-2432S028R** with two USB ports |
| Processor | Classic ESP32 with 4 MB flash |
| Screen | 320 × 240, ILI9341_2 compatible |
| Touch | XPT2046 resistive |
| Companion | Wired C5 FullGate with M1 hotspot |

**New display?** Start with [Prepare the display](https://github.com/Hellz0wnzJ00/hellzgate/blob/main/docs/cyd/README.md#prepare-the-display). If you don’t have the matching bench package, [contact HellzGate](https://hellzgate.com/contact.html) before flashing.

**Already running Control Panel 0.2?**

1. Start M1 and confirm its local dashboard opens on your phone.
2. Power the CYD over USB. On first boot, tap the calibration crosses with a stylus.
3. Look for **M1 ONLINE**. Open **Nodes** and compare one node’s ID and status with the dashboard.

[Pairing walkthrough](https://github.com/Hellz0wnzJ00/hellzgate/blob/main/docs/cyd/README.md#connect-to-your-gate) · [Troubleshooting](https://github.com/Hellz0wnzJ00/hellzgate/blob/main/docs/cyd/README.md#if-something-looks-wrong)

### What’s on the panel?

The 0.2 design puts start, stop and mode selection under **Survey**. **Nodes** shows which boards are reporting. Use the panel only for authorized surveys.

The bench build compiled and passed host-side checks. Touch alignment, display output, reconnects and live commands still need hardware testing. The walkthrough uses the M1 interface in HellzGate firmware v0.8.4 Beta for the I²C cluster. Compatibility with newer versions is unconfirmed.

## Founders Edition

**Four testers. Four numbered displays.**

To OnlyFin, BIG_JAKE, Frostbyte and Valleytech Custom Solutions, thank you for testing early builds, sending logs and telling me when something didn’t look right. Your feedback shaped HellzGate. I’m reserving the first four Founders Edition CYDs for you, one each.

— **Hellz**

<div align="center">

| Edition | Reserved for | Repository |
| :---: | :---: | :---: |
| Founders Edition | **OnlyFin** | [GateLink](https://github.com/OnlyFin/GateLink-Releases/tree/main) |
| Founders Edition | **BIG_JAKE** | [hellzgate-cyd-firmware](https://github.com/Big-Jake44/hellzgate-cyd-firmware) |
| Founders Edition | **Frostbyte** | [FrostBurn](https://github.com/Frostbyte-Builds/FrostBurn) |
| Founders Edition | **Valleytech Custom Solutions** | Pending |

</div>

---

**Need help with your display?** [Open a CYD issue](https://github.com/Hellz0wnzJ00/HellzGate-CYD/issues/new) with the board label, panel version, M1 version and what you saw on screen. Leave out passwords, location data and raw survey logs.

<p align="center"><strong>HellzGate LLC</strong> · <a href="https://hellzgate.com/">HellzGate.com</a> · <a href="https://hellzgate.com/contact.html">Contact</a></p>
