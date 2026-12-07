# 🛡️ Enterprise Multi-Branch Network Security & Site-to-Site IPsec VPN (FortiGate)

![FortiOS](https://img.shields.io/badge/FortiOS-v7.0.12-red?logo=fortinet&logoColor=white)
![Emulator](https://img.shields.io/badge/Emulator-EVE--NG-blue)
![VPN](https://img.shields.io/badge/VPN-Site--to--Site%20IPsec-green)
![Status](https://img.shields.io/badge/Status-Completed%20%26%20Verified-brightgreen)

## 📌 Project Overview
An end-to-end enterprise network security lab built and validated in **EVE-NG** using dual **FortiGate (FortiOS v7.0.12)** firewalls interconnecting Headquarters (**HQ**) and a remote branch (**BRANCH**) over an upstream WAN/ISP network (`192.168.178.0/24`).

> 📄 **Full Technical Lab Report (6 Pages / 24 Figures):**  
> [View Lab Report PDF](FortiGate%20Multi-Branch%20Network%20Security%20&%20IPsec%20VPN%20Lab.pdf)

---

## 🏗️ Network Architecture & IP Addressing

| Site / Node | Interface / Client | IP Address / Subnet | Gateway | Role / Description |
| :--- | :--- | :--- | :--- | :--- |
| **HQ (`Fortinet_1`)** | `port1` (WAN) | `192.168.178.138/24` | `192.168.178.2` | External WAN & IPsec VPN Termination |
| **HQ (`Fortinet_1`)** | `port2` (LAN) | `10.10.10.1/24` | — | Internal Gateway & DHCP Server (`.2 - .254`) |
| **HQ Endpoints** | `Ahmed` (VPCS) / `Esmail` (Slax) | `10.10.10.2` / `10.10.10.3` | `10.10.10.1` | Corporate LAN Workstations |
| **BRANCH (`Fortinet_2`)** | `port1` (WAN) | `192.168.178.139/24` | `192.168.178.2` | External WAN & IPsec VPN Termination |
| **BRANCH (`Fortinet_2`)** | `port2` (LAN) | `10.10.20.1/24` | — | Internal Gateway & DHCP Server (`.2 - .254`) |
| **BRANCH Endpoints** | `Mohamed` (VPCS) / `Omer` (Slax) | `10.10.20.2` / `10.10.20.3` | `10.10.20.1` | Remote Branch Workstations |

---

## ⚙️ Implemented Security Controls & Verification

1. **Network Segmentation & DHCP Services:** Configured isolated LAN subnets per site (`10.10.10.0/24` for HQ, `10.10.20.0/24` for BRANCH) with dynamic IP allocation and device detection on `port2`.
2. **Administrative Hardening & RBAC:** Replaced reliance on the default `admin` account with a dedicated `super_admin` account (`Ahmed`) and enforced least privilege via a custom `IT_Group` admin profile (Read/Write on `Network`, Read-Only across security & system modules).
3. **Static Routing & Outbound NAT:** Configured default static routes (`0.0.0.0/0` via `192.168.178.2`), validated FortiGate's **Implicit Deny** behavior prior to policy creation, and enabled flow-based `LAN_TO_WAN` policies with dynamic interface NAT.
4. **Firewall User Authentication (Captive Portal):** Bound `internal_network` and the `Authentication_user` group (`seif` on HQ, `Ahmed` on BRANCH) to `LAN_TO_WAN`, verifying portal redirection (`:1000/fgtauth`) and session attribution in **Forward Traffic Logs**.
5. **UTM Threat Prevention (AntiVirus & Web Filtering):**
   * **Flow-Based AntiVirus:** Blocked malicious payloads across HTTP, SMTP, POP3, IMAP, FTP, and CIFS with SSL `certificate-inspection`, verified using the EICAR test file over HTTPS (`https://secure.eicar.org`).
   * **Static URL Web Filtering:** Enforced wildcard URL blocking (`tiktok.com` on HQ; `tiktok.com` and `youtube.com` on BRANCH) verified via `HTTP ERROR 403`.
6. **Site-to-Site IPsec VPN (HQ ↔ BRANCH):** Deployed an encrypted IPsec tunnel (`IPsec_HQ_BRANCH` / `IPsec_BRANCH_HQ`) using Pre-Shared Key authentication and NAT-exempt policies (`No NAT between sites`), verified by tunnel **Up** status and bidirectional ICMP reachability (`10.10.10.2` ↔ `10.10.20.2`).

---

## 🛠️ Technologies Used
* **Firewall:** Fortinet FortiGate VM (`FortiOS v7.0.12`)
* **Emulation:** EVE-NG
* **Endpoints:** Slax Linux & VPCS
