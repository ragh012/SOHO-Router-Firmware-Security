# SOHO Router Firmware Security

## Project Overview

Hardware-Assisted Firmware Reverse Engineering, Penetration Testing and Supply-Chain Implant Detection of SOHO Router Firmware.

This project was undertaken as part of the Semester VII B.Tech Electronics and Communication Engineering curriculum at IIIT Senapati, Manipur (2026).

The study explores the intersection of hardware security, firmware analysis, embedded systems and cybersecurity through controlled experimentation on SOHO routers.

## Research Objectives

- Explore hardware-assisted firmware acquisition techniques.
- Examine firmware architecture and security configurations.
- Investigate potential firmware-level security vulnerabilities.
- Study persistent firmware modifications and factory-reset behaviour.
- Examine firmware integrity and restoration mechanisms.
- Explore the potential security implications of firmware supply-chain modifications.

## Hardware and Software Tools

### Hardware
- CH341A SPI flash programmer
- EZP2019+ programmer
- CP2102 USB-to-UART interface
- SOIC-8 test clip
- SOHO router test devices

### Software
- Kali Linux
- Binwalk
- Ghidra
- FirmAE
- Python

## Research Methodology

1. Hardware identification and interface examination.
2. Firmware acquisition through SPI flash extraction.
3. Firmware extraction and static analysis.
4. Controlled vulnerability assessment.
5. Investigation of firmware persistence and integrity.
6. Firmware restoration and validation.
7. Documentation of experimental observations.

## Key Observations

- Identified insecure firmware configurations and credential storage concerns.
- Observed that certain firmware modifications persisted following a conventional factory reset.
- Examined the effectiveness of flash reprogramming for firmware restoration.
- Documented the security implications of persistent firmware modifications in embedded network devices.

## Security Analysis Utilities

Python-based utilities were developed with AI assistance using Anthropic's Claude under the CVP programme to support firmware security analysis.

- FirmCreds
- FirmAudit
- FirmScan

AI assistance was used during development, alongside experimental testing and evaluation.

## Individual Contributions

- Hardware experimentation and firmware acquisition.
- Firmware reverse engineering and security assessment.
- Investigation and validation of experimental observations.
- AI-assisted security utility development.
- Technical documentation and academic report preparation.

## Project Status

- Academic project: Completed in November 2026.
- Public repository: Documentation in progress.
- Redacted report, supporting materials and selected utilities will be added following review and approval.

## Ethical Considerations

The project was undertaken for academic and educational purposes within a controlled testing environment.

Sensitive credentials, confidential information, proprietary firmware dumps and other potentially sensitive research artefacts are excluded from public release.

## Acknowledgements

This work was carried out as part of the undergraduate academic curriculum at IIIT Senapati, Manipur, with guidance from the project supervisor and contributions from fellow team members.

## Author

Raghul M

B.Tech Electronics and Communication Engineering  
IIIT Senapati, Manipur (2023–2027)

Research Interests: Hardware Security, Firmware Reverse Engineering, IoT Security and Embedded Systems Security.
