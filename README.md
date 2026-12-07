# BadgerRF

**A modular wireless penetration testing platform.**

BadgerRF is an open-source hardware and software project focused on building a portable, modular device for wireless security research, authorized penetration testing, and protocol experimentation.

Built around a Raspberry Pi core, BadgerRF brings together multiple wireless interfaces in a single expandable platform, providing a foundation for exploring and analyzing different wireless technologies.

## Overview

BadgerRF is designed with modularity and extensibility in mind. Instead of relying on a fixed set of wireless capabilities, the platform separates its core processing unit from individual wireless interfaces.

### Wireless Interfaces

| Module    | Technology        | Purpose                                      |
| --------- | ----------------- | -------------------------------------------- |
| Wi-Fi     | IEEE 802.11       | Wireless network security testing            |
| Bluetooth | Bluetooth / BLE   | Bluetooth security research                  |
| Sub-GHz   | CC1101            | Sub-GHz radio experimentation                |
| Expansion | Modular interface | Support for additional wireless technologies |

## Architecture

The platform consists of several interconnected components:

- **Core System** — Raspberry Pi-based processing and control.
- **Wireless Modules** — Dedicated interfaces for different wireless technologies.
- **Expansion Interface** — A flexible hardware interface for integrating additional wireless modules.
- **Mobile Application** — A mobile interface for device control and interaction.

## Repositories

| Repository                                                 | Description                                                    |
| ---------------------------------------------------------- | -------------------------------------------------------------- |
| [Hardware](https://github.com/BadgerRF/hardware)           | Electronic designs, KiCad projects, schematics and PCB layouts |
| [Firmware](https://github.com/BadgerRF/firmware)           | Firmware for wireless interfaces and supporting hardware       |
| [Software](https://github.com/BadgerRF/software)           | Core device software and system components                     |
| [Mobile App](https://github.com/BadgerRF/mobile-app)       | Mobile application for device interaction                      |
| [Documentation](https://github.com/BadgerRF/documentation) | Technical documentation, guides and project specifications     |

*Repository links will become active as the corresponding repositories are created.*

## Development Status

\<details> \<summary>Project roadmap\</summary>

- [x] Initial hardware architecture
- [x] Core component selection
- [ ] Wireless interface integration
- [ ] Custom PCB development
- [ ] Core software development
- [ ] Mobile application development
- [ ] Hardware assembly
- [ ] System integration and testing
- [ ] Documentation and release

\</details>

BadgerRF is currently under development. Features and hardware capabilities are subject to change as the project evolves.

## Contributing

Contributions, ideas, documentation improvements, and hardware experiments are welcome.

If you're interested in contributing, explore the repositories and open an issue to discuss proposed changes.

## Disclaimer

BadgerRF is intended for educational purposes, authorized penetration testing, wireless security research, and controlled experimentation.

Use the platform responsibly and only test networks and devices for which you have explicit authorization. Users are responsible for complying with applicable laws and regulations.

---

**BadgerRF** · Explore. Analyze. Secure.

