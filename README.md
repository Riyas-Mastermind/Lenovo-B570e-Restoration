# ♻️ Project Resurrection: Lenovo B570e Restoration

![Status](https://img.shields.io/badge/Status-Operational-brightgreen)
![Device](https://img.shields.io/badge/Device-Lenovo_B570e-blue)
![OS](https://img.shields.io/badge/OS-Windows_10_Pro_N-0078D6)

## 📖 Executive Summary
This project documents the successful restoration and modernization of a legacy **Lenovo B570e** laptop. Recovered from a non-functional state ("e-waste"), the device underwent hardware diagnostics, thermal maintenance, and a custom software deployment.

Despite significant hardware constraints (2GB RAM, Mechanical HDD), the system was successfully upgraded to **Windows 10 Pro N**, repurposing a 2011-era machine for modern basic computing tasks.

## ⚙️ Technical Specifications

The restoration centered around the original OEM hardware configuration.

| Component | Detail | Notes |
| :--- | :--- | :--- |
| **Processor** | Intel Core i3-2310M (2.10 GHz) | Sandy Bridge Architecture (2 Cores / 4 Threads) |
| **RAM** | 2GB DDR3 (Single Channel) | *Primary System Bottleneck* |
| **Storage** | **WDC WD7500BPVT-24HXZT3** | 750GB (698GB Usable), 5400 RPM, 8MB Cache |
| **Display** | 15.6" HD (1366x768) | LED Backlit |
| **Input** | External USB HID | *Internal Keyboard Controller Failure* |

## 🔧 Restoration Log

### Phase 1: Hardware Diagnostics
**Initial State:** The device triggered a power LED but failed to POST (Power On Self Test), resulting in a boot loop/blank screen.
* **Root Cause Analysis:** 1.  **Thermal Throttling:** The cooling fan and heat exchange fins were 90% obstructed by dust accumulation, likely triggering thermal safety shutdowns.
    2.  **Input Failure:** The internal keyboard matrix was causing ghost inputs or shorting, preventing BIOS access.

### Phase 2: Physical Maintenance
* **Thermal System:** The chassis was disassembled. The heat sink assembly was removed, the fan (Sunon MagLev) was cleaned of particulate matter, and the thermal pathway was cleared.
* **Connectivity:** All ribbon cables (Trackpad, Power Button, Display) were re-seated to ensure continuity.

![Maintenance](./images/motherboard_clean.jpg)
*Fig 1: Internal layout during thermal maintenance.*

### Phase 3: Software Deployment
**Challenge:** Installing a modern OS (Windows 10) on a 5400 RPM HDD with only 2GB of RAM.

* **OS Choice:** Windows 10 Pro N (Chosen for reduced media bloatware).
* **Partition Strategy:** * *Partition 1:* 650GB [Primary/NTFS] - System & Data.
    * *Partition 2:* System Reserved/Recovery.
* **Installation Metrics:**
    * *Total Time:* **2 hours, 30 minutes**.
    * *Bottleneck:* The Windows installer creates a high volume of random I/O operations. The WD7500BPVT (Mechanical HDD) combined with low RAM (forcing pagefile usage on the slow drive) caused the extended install time.

## 📊 Performance Analysis

| Metric | Observation | Technical Context |
| :--- | :--- | :--- |
| **Boot Time** | Slow (~90s) | Limited by HDD seek times (5400 RPM). |
| **Idle RAM Usage** | ~1.4GB / 2.0GB | Windows 10 baseline is high for this hardware. |
| **Thermal Status** | Stable | Fan cleaning successfully resolved the shutdown loops. |

## 📸 Gallery

| Motherboard | Cleaned Fan | Setup Screen | Final Desktop |
| :---: | :---: | :---: | :---: |
| ![Mobo](./images/1_mobo.jpg) | ![Fan](./images/2_fan.jpg) | ![Setup](./images/3_setup.jpg) | ![Desktop](./images/4_desktop.jpg) |

## 🔮 Future Roadmap
To mitigate the I/O bottleneck observed during installation:
1.  **SSD Upgrade:** Replacing the WDC WD7500BPVT with a SATA SSD would reduce boot times by ~400%.
2.  **RAM Expansion:** Upgrading to 4GB or 8GB DDR3 would prevent aggressive pagefile swapping.

---
*Project maintained by M MOHAMMED RIYAZ*
