# Hercules

**An open-source cybersecurity monitoring suite for Linux.**

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Python-3-blue)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)

## Overview

Sentinel is a planned desktop cybersecurity application for Fedora Linux that brings system monitoring, network analysis, file integrity verification, and suspicious activity detection into a centralized graphical interface.

## Planned Features

- Real-time network traffic monitoring and authorized device discovery
- Packet capture and protocol analysis
- CPU, RAM, and process monitoring
- SHA-256 file integrity verification
- Authentication log analysis and security alerts
- System vulnerability and configuration auditing
- Searchable security event database
- Interactive security dashboard

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| PySide6 | Desktop GUI |
| Qt Designer | Visual GUI design |
| PyQtGraph | Real-time visualization |
| Scapy | Network packet analysis |
| psutil | System monitoring |
| hashlib | Cryptographic hashing |
| SQLite | Security event storage |
| systemd Journal | Linux log analysis |
| Pytest | Automated testing |
| Git | Version control |
| RPM | Fedora distribution |

## Proposed Project Structure

```text
Sentinel/
├── sentinel/
│   ├── main.py
│   ├── gui/
│   ├── network/
│   ├── monitoring/
│   ├── integrity/
│   ├── detection/
│   ├── database/
│   └── utils/
├── assets/
├── tests/
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Development Roadmap

### Phase 1 — Foundation
- [ ] Set up Python virtual environment and Git repository
- [ ] Establish project architecture
- [ ] Create main application window and navigation

### Phase 2 — System Monitoring
- [ ] CPU and memory monitoring
- [ ] Process monitoring
- [ ] Real-time graphs

### Phase 3 — Network Security
- [ ] Authorized packet capture and device discovery
- [ ] Protocol analysis and traffic visualization

### Phase 4 — Threat Detection
- [ ] File integrity monitoring
- [ ] Authentication log analysis
- [ ] Rule-based suspicious activity detection and alerts

### Phase 5 — Data Management
- [ ] SQLite integration
- [ ] Searchable security event history
- [ ] Report exporting

### Phase 6 — Release
- [ ] Automated testing and bug fixes
- [ ] Documentation and screenshots
- [ ] Fedora RPM packaging
- [ ] Sentinel v1.0 release

## Installation

Installation instructions will be added when the initial development release is ready.

## Project Objectives

Learn practical Python, software engineering, defensive cybersecurity, network programming, Linux administration, GUI development, databases, and cryptography by building a functional portfolio project.

## Security and Ethical Use

Sentinel is intended for defensive security and authorized system and network monitoring. It is not a replacement for antivirus software or a firewall. Use least-privilege access, avoid collecting unnecessary sensitive data, and monitor only systems and networks you own or have permission to monitor.

## Contributing

Suggestions and contributions are welcome as the project develops.

## License

To be determined.

## Start Date Dec 8, 2026 

---

**Hercules — Monitor. Detect. Protect.**
