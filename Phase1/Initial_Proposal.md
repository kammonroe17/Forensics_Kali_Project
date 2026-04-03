# Forensics Project: Kali Linux Installation and Tool Identification

## Project Title
Forensic Analysis Using Kali Linux: Acquisition, Analysis, and Reporting

## Introduction
This project involves setting up a Kali Linux environment to perform digital forensic investigations. It includes installation, forensic tool selection, evidence acquisition, analysis, and reporting using GitHub version control.

---

## Kali Linux Installation Plan

### Method
Local installation using VirtualBox VM.

### Justification
VirtualBox provides isolated environment and safe forensic testing without affecting host system.

### Pre-installation Steps
- Download Kali Linux ISO
- Install VirtualBox
- Allocate 2–4 GB RAM and 20+ GB storage
- Create virtual machine

### Post-installation Configuration
- Update system: sudo apt update && sudo apt upgrade
- Install forensic tools: autopsy, volatility, wireshark, tcpdump

---

## Forensic Tools Identification

### Disk Imaging
- dc3dd → Bit-by-bit disk imaging
- Guymager → Forensic image acquisition

### Memory Analysis
- Volatility → RAM analysis
- LiME → Memory acquisition

### Network Analysis
- Wireshark → Packet analysis
- tcpdump → Traffic capture

### Malware Analysis
- Strings → Extract readable data
- YARA → Pattern detection

---

## Evidence Strategy
Use disk imaging and memory analysis to collect forensic evidence from a controlled VM environment. Maintain chain of custody and verify integrity using hashes.
