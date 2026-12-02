## ProjectGPU2015
**Extending Intel graphics driver compatibility to older Windows releases.**

A community-driven compatibility project focused on modified Intel Graphics INF files, hardware-specific adaptations, and alternative driver installation methods.

---

## About

This project aims to improve Intel integrated graphics compatibility with older Windows operating systems.

It provides community-maintained, modified INF files and documentation to help users install compatible Intel graphics drivers on systems that may not be supported by the original driver configuration.

The project focuses on:

- Windows 8.1 compatibility.
- Early Windows 10 compatibility.
- Hardware-specific INF modifications.
- Original driver package references.
- Community-developed compatibility methods.

This project does not redistribute complete Intel driver packages.

---

## Operating System Compatibility

| Operating System | NT Version | Support |
|---|---|---|
| Windows 8.0 | NT 6.2 | Not guaranteed |
| Windows 8.1 | NT 6.3 | Official project target |
| Windows 10 Pre-RTM | NT 10.0 | Official project target |
| Windows 10 1507 | NT 10.0 | Official project target |
| Windows 10 1511 | NT 10.0 | Official project target |
| Windows 10 1607 | NT 10.0 | Official project target |
| Windows 10 Technical Preview | NT 6.4 | Community ports only |
| Windows 10 1703 and later | NT 10.0 | Existing Intel driver support may be available |

### Compatibility Notes

**Windows 8.1 — NT 6.3**

The primary target operating system.

**Early Windows 10 — NT 10.0**

Pre-RTM Windows 10 builds and official releases 1507, 1511, and 1607 are included in the official project scope.

**Windows 10 Technical Preview — NT 6.4**

Not officially supported. Compatibility modifications for these builds are welcome as independent community ports only.

**Windows 8.0 — NT 6.2**

Compatibility is not guaranteed. Community contributions are welcome.

**Later Windows 10 releases**

Later releases may already have appropriate Intel driver support. This project primarily focuses on older operating systems and driver compatibility gaps.

---

## Distribution Policy

The project distributes:

- Modified Intel Graphics INF files.
- Hardware-specific modifications.
- Installation instructions.
- Original driver download references.

The project does not intend to redistribute complete proprietary Intel driver packages.

Users must obtain the original full driver package separately and use the corresponding modified INF.

**A modified INF file is not a complete graphics driver.**

---

## Hardware Compatibility

Compatibility depends on several factors:

- Intel GPU generation and model.
- PCI hardware ID.
- Original driver version.
- Windows version and build.
- Driver architecture and available components.

Hardware-specific modifications should only be considered verified when they have been tested on the corresponding configuration.

---

## Installation Information

Installation instructions are provided alongside the relevant compatibility modifications.

Before proceeding:

1. Identify your Intel GPU and hardware ID.
2. Check the required original driver version.
3. Obtain the appropriate original driver package.
4. Follow the applicable modification and installation instructions.

### Important

Modified drivers may require additional signing arrangements depending on the operating system and driver package.

Always retain the original driver package and prepare a recovery method before testing.

---

## Community Contributions

Community contributions are welcome!

The project encourages developers and enthusiasts to contribute:

- Hardware-specific INF modifications.
- Alternative compatibility methods.
- Windows version compatibility testing.
- Installation documentation.
- Independent community ports.

Contributors should provide accurate hardware IDs, driver versions, Windows builds, and testing results.

### Community Ports

Alternative approaches and unsupported Windows versions are welcome.

In particular, NT 6.4-based Windows 10 Technical Preview compatibility work is considered community-maintained and is not part of the official support scope.

Community developers are free to explore alternative methods and submit contributions, provided they document their work clearly.

---

## Disclaimer

This is an independent community project and is not affiliated with, endorsed by, or supported by Intel Corporation or Microsoft Corporation.

Intel trademarks and original driver components belong to their respective owners.

Original driver packages remain subject to their respective licenses. Users are responsible for obtaining those packages through appropriate sources.

Modified INF files are provided for compatibility research and community testing.

No guarantee of compatibility, stability, or functionality is provided.

Use modified drivers at your own risk.

---

## Credits

Thanks to the developers, testers, and Windows enthusiasts who contribute hardware compatibility research, driver modifications, testing results, and documentation.

---

**Keeping older Windows releases usable, one driver at a time.**

Made for the Windows enthusiast community.
