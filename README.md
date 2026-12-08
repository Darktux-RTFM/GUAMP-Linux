# GUAMP-Linux

### Bringing mainline Linux to the Motorola Moto G9 Play

GUAMP-Linux is an independent experimental Linux development project targeting the Motorola Moto G9 Play (XT2083-3), powered by the Qualcomm Snapdragon 662 (SM6115).

The goal is to investigate, develop and eventually run a native Linux environment on this device.

This is an independent community project. It is not affiliated with Motorola or Qualcomm.

## Project status

**Experimental development – work in progress**

Current development includes:

- Mainline Linux kernel adaptation for Qualcomm SM6115.
- Motorola GUAMP device-tree integration.
- HLT display variant investigation (ILI9882H).
- Experimental Motorola display driver development.
- Qualcomm PMI632 LCDB regulator driver development.
- Custom ARM64 kernel builds.
- Minimal BusyBox-based Linux initramfs development.
- Fastboot-based experimental kernel testing.

**A complete, successful Linux boot has not yet been achieved.** Current work is focused on early kernel initialisation and hardware bring-up.

No claim is made that this device currently runs a fully working Linux system.

## Hardware target

| Component | Details |
|---|---|
| Device | Motorola Moto G9 Play |
| Model | XT2083-3 |
| Codename | guamp |
| Platform | Qualcomm SM6115 |
| SoC | Snapdragon 662 |
| Display variant | HLT |
| Display controller | ILI9882H |
| Resolution | 720 × 1600 |
| Power management | Qualcomm PMI632 |

## Development areas

- **Kernel:** Mainline Linux development and hardware support.
- **Device tree:** Motorola GUAMP and SM6115 platform integration.
- **Display:** HLT ILI9882H panel investigation and driver development.
- **Power management:** Experimental PMI632 LCDB regulator support.
- **Userspace:** Minimal BusyBox-based initramfs, with the initial goal of reaching a Linux terminal.
- **Boot investigation:** Qualcomm boot behaviour, console output and early kernel initialisation.

## Repository contents

This repository will contain project documentation, selected development material and supporting files.

The full local development environment includes separate kernel source trees, build output, stock firmware, diagnostics and backups. These are not automatically included in this public repository.

## Acknowledgements

GUAMP-Linux builds on the work of many contributors and projects.

- **Darktux** – project lead, hardware investigation, HLT-specific development, integration, testing and documentation.
- **Val Packett** – original upstream Motorola SM6115 device-tree contributions, including GUAMP and CEBU support.
- **OpenAI ChatGPT (GPT-6)** – AI-assisted technical research, troubleshooting, code assistance, development guidance and documentation.
- **Linux kernel developers and maintainers** – the upstream Linux kernel and its supporting community.
- **BusyBox contributors** – the lightweight userspace tools used in this project.
- **Motorola and Qualcomm** – the hardware platforms and technical ecosystem being investigated.

Original authorship and copyright remain with their respective contributors. Individual source files retain their applicable licence notices.

## Disclaimer – experimental software

GUAMP-Linux is independent experimental software provided for educational, research and development purposes.

**Use entirely at your own risk.**

- Experimental kernels, boot images, scripts and modifications may cause device malfunction, boot failure, data loss or permanent hardware damage.
- No guarantee is made that any software or instructions will work as intended.
- Users are responsible for their own devices, backups, modifications and recovery procedures.
- Project contributors accept no responsibility for damage, loss or other consequences arising from use or misuse of this project, to the extent permitted by applicable law.
- This project is not affiliated with, endorsed by or supported by Motorola or Qualcomm.
- No warranties are provided, express or implied.

If you do not understand the risks, do not install or execute the software.

## Project philosophy

**Understand the hardware. Develop the drivers. Bring up Linux. Get a terminal running.**

One step at a time.

**GUAMP-Linux – independent development, open collaboration.**
