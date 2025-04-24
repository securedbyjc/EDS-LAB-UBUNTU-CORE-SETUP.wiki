# 🛡️ EDS Cybersecurity Lab Core

Welcome to the Wiki for the Eagle Defense Systems Cybersecurity Lab. This lab environment is built on Ubuntu Server 24.04 LTS and serves as the foundation for testing, security research, GRC automation, and DevSecOps deployment scenarios.

## 🧰 What's Inside

- Hyper-V virtual lab environment
- Static IP and gateway routing with Netplan
- OpenSSH for remote access
- Snapshot-based configuration testing
- Future support for Kali, Parrot OS, Docker, and compliance frameworks

## 📌 Quick Start
```bash
chmod +x scripts/*.sh
sudo ./scripts/setup_network.sh
sudo ./scripts/system_update.sh

## 📁 Wiki Pages Outline:

1. Home

 * Overview of the lab

 * Purpose of the core Ubuntu setup

2. Installation Steps

* ISO source

* Hyper-V setup

* Netplan config

* SSH verification

3. Troubleshooting Guide

* YAML indentation

* gateway4 → routes migration

* eth0 DOWN

* Hyper-V bridge config

4. Script Usage

* setup_network.sh

* system_update.sh

* Output examples

5. Future Roadmap

* Parrot & Kali install

* Snapshots

* Docker & GRC tool deployment

* Zero Trust & EDR testing layers

6. Lessons Learned

* Bridging over Wi-Fi vs Ethernet

* Git merge mishaps 😅

* Value of snapshotting early


