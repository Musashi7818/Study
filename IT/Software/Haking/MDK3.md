---
tags:
  - hackingtool
  - Internet
---

Is a wireless attack tool for [[IEE]] [[802.11]] networks.
![MDK3|306](https://www.kali.org/tools/mdk3/images/mdk3-logo.svg)

---
MDK is a proof-of-concept tool to exploit common [[IEE]] [[802.11]] ([[Wi-fi]]) protocol weakness.

# Features:
- Bruteforce MAC Filters.
- Bruteforce hidden [[SSID]]s (some small SSID wordlists included).
- Probe networks to check if they can hear you.
- Intelligent Authentication-DoS to freeze APs (with success checks).
- FakeAP - Beacon Flooding with channel hopping (can crash NetStumbler and some buggy drivers)
- Disconnect everything (aka AMOK-MODE) with Deauthentication and Disassociation packets.
- WPA TKIP Denial-of-Service.
- WDS Confusion - Shuts down large scale multi-AP installations.

**Installed size:** `174 KB`  
**How to install:** `sudo apt install mdk3`

