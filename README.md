# VBGRAMG DSC Setup — KoushikTech

**Maintained by:** Koushik Sarkar  
**Website:** [www.koushiktech.co.in](https://www.koushiktech.co.in)  
**GitHub:** [github.com/Koushikeditz0](https://github.com/Koushikeditz0)

---

## Overview
Automated Windows setup script (`KoushikTech-VBGRAMG-DSC-Setup.bat`) to configure **Mozilla Firefox**, **32-bit Java (JRE)**, **Deployment Rule Set**, and **certificates** for **VB-G RAM G** Digital Signature Certificate (DSC) signing.

---

## How to Use

1. **Close Mozilla Firefox** completely (make sure it is not running in the background).
2. Download `KoushikTech-VBGRAMG-DSC-Setup.bat` from this repository.
3. **Right-click** on `KoushikTech-VBGRAMG-DSC-Setup.bat` and select **Run as administrator**.
4. Click **Yes** when the Windows User Account Control (UAC) prompt appears.
5. Wait for the setup to download the required files and finish configuring your system.
6. Install your **USB DSC Token driver** separately (e.g., **HYP2003 / ePass2003**) if not already installed.

---

## Important Notes

- **Firefox Auto-Update:** Keep automatic updates disabled in Firefox (`Settings -> General -> Firefox Updates -> Never check for updates`) so Java NPAPI support stays active.
- **Optional Offline JRE Pinning:** If you want to install a specific 32-bit Java version, place `jre-8u*-windows-i586.exe` in the same folder as `KoushikTech-VBGRAMG-DSC-Setup.bat` before running it.
- **Portal Navigation Tip:** If dropdown menus on `homedpc.aspx` do not expand in older Firefox versions, open the page in **Chrome** or **Edge**, right-click the required link -> **Copy link address**, and paste it into Firefox.

---

## Support
For assistance, visit [www.koushiktech.co.in](https://www.koushiktech.co.in).
