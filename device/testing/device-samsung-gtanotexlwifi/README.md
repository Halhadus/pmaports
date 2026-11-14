# Samsung Galaxy Tab A 10.1 with S Pen (SM-P580)

Mainline-based kernel port for `samsung-gtanotexlwifi`. Select the matching BOE, BOE-v2 or CPT panel through the kernel variant. The table records Linux 7.3.4 tests under Mobian. Nura installation, boot and the BOE-v2/CPT panels are untested.

| Function | Kernel-port status |
|---|---|
| Boot, CPU, CPUFreq, display, Panfrost, touch, rotation | Working |
| eMMC HS400 ES, Wi-Fi, USB peripheral, speaker, USB charging | Working |
| Cameras | Raw/Software ISP capture works; image quality partial; Nura libcamera 0.8 integration untested |
| Bluetooth, battery/thermal, internal mic, microSD | Partial; microSD voltage-switch warning |
| Rear actuator / EEPROM | Transfer/bind failures |
| S Pen, SX9306 SAR, GNSS, USB host, hardware ISP | Unsupported |
| Suspend/resume, other panels/revisions | Untested |

The boot chain is S-BOOT → U-Boot → systemd-boot. The FAT32 boot and ext4 root filesystems reside in a disk image inside USERDATA.

Full hardware matrix and installation tooling: <https://github.com/Halhadus/p580-nura>.
