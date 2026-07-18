[🇩🇪 Deutsch](README.md) | 🇬🇧 **English** | [🇫🇷 Français](README.fr.md)

# Locked Out

## How to reclaim full sovereignty over an organization-managed notebook

### A complete technical guide to BIOS locks, self-encrypting drives, and operating system reinstallation

---

*Hardware Solutions & Phreaking 101 – Volume 1*

*A hands-on reference for IT consulting, endpoint security, and device recovery*

---

## Imprint and License

This work documents real technical procedures for restoring full control over a lawfully acquired computer system. It is aimed at IT professionals, security researchers, system administrators, and technically proficient end users.

**License for the source edition (GitHub):** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) — see [LICENSE](LICENSE)

**Book edition:** All rights to the printed and digital book edition reserved. The underlying technical procedures are in the public domain; the specific presentation, structuring, and wording of this work are subject to copyright.

**Disclaimer:** The procedures described in this guide result in complete and irreversible data loss on the treated device. The author assumes no liability for damage, data loss, or legal consequences arising from the application of the described methods. The procedures may only be applied to devices over which the user holds full and demonstrable ownership rights.

---

## Preface

Every year, hundreds of thousands of notebooks from companies, government agencies, and educational institutions change hands. They are decommissioned, sold, donated, or handed over to employees and course participants. Many of these devices are first-class hardware — and yet they frequently end up as electronic waste, because their new, rightful owner cannot get them running.

The reason is rarely a hardware defect. The reason is a chain of security mechanisms designed for enterprise use that nobody removed after handover: locked BIOS settings, management agents anchored in firmware, virtualized storage controllers, and hardware-encrypted drives.

To someone without deep technical knowledge, such a device simply looks broken. It cannot be reset, no new operating system can be installed, and every setting carries the discouraging note "managed by your organization."

This guide walks through a real device from start to finish — an Acer TravelMate P216-51-TCO from a continuing-education institution — to show how this chain can be systematically and legally dissolved. It is not a theoretical work. Every step was carried out on real hardware, every error that occurred is documented, and every dead end is named so the reader can avoid it.

The ambition is twofold: the guide should give the practitioner a concrete, traceable step-by-step manual. At the same time, it should explain the underlying technologies well enough that the reader can transfer the knowledge to other devices and other manufacturers. Once you understand the concepts behind Intel VMD, TCG OPAL, and Absolute Persistence, you are no longer dependent on a single how-to — you can analyze any comparable lock yourself.

Sovereignty over one's own hardware is no longer a given. This guide is a contribution toward reclaiming it.

---

## Table of Contents

**Part I – Fundamentals**
1. Introduction and Objectives
2. Legal Framework
3. The Four Lock Layers at a Glance
4. Hardware Specification of the Example Device
5. Tools, Software, and Preparation

**Part II – Recovery Step by Step**
6. Phase 1 – BIOS Access and Supervisor Password
7. Phase 2 – Disabling the Absolute Persistence Module
8. Phase 3 – Secure Boot and Boot Configuration
9. Phase 4 – Creating the Installation Media Correctly
10. Phase 5 – Intel VMD Controller
11. Phase 6 – Unlocking the OPAL Self-Encrypting Drive
12. Phase 7 – Windows Installation and OOBE Bypass
13. Phase 8 – Driver Installation and Finalization

**Part III – Reference**
14. Troubleshooting Matrix
15. Technical Background in Detail
16. Lessons Learned
17. Glossary
18. Command Reference
19. Further Resources

---

# Part I – Fundamentals

## 1. Introduction and Objectives

### 1.1 Who this guide is for

This guide addresses three groups of readers. First, IT service providers and consultants who regularly deal with refurbishing used enterprise hardware. Second, security researchers and system administrators who want to understand the mechanisms of modern endpoint security from a recovery perspective. Third, technically proficient end users who want to bring a lawfully acquired but locked device into operation.

### 1.2 What this guide delivers

The guide walks through the complete recovery process using a single, continuous real-world case. It covers not only the successful path but deliberately documents failed attempts as well, since understanding a dead end is often more instructive than merely knowing the solution.

### 1.3 What this guide does not deliver

This guide is not an instruction manual for bypassing security mechanisms on someone else's device. It does not cover procedures for guessing, cracking, or bypassing a valid BIOS supervisor password through hardware manipulation of the BIOS chip. Where such procedures exist, they are mentioned for completeness but not carried out, since they are simply not necessary on one's own device.

---

## 2. Legal Framework

The legal assessment of the procedures described here depends entirely on the ownership status of the device.

If the user is the lawful and unrestricted owner of the device, that ownership also includes the right to remove installed software, change the operating system, and modify firmware settings. Management software and encryption set up by a previous organization do not override this right.

The situation is different for leased, rented, or merely loaned devices where ownership remains with the organization. Here, the described interventions may be a breach of contract or unlawful.

When in doubt, obtain written confirmation from the handing-over organization prior to proceeding that the device has been released for free private use. The example device in this guide was explicitly transferred into the participant's ownership after completion of a course.

---

## 3. The Four Lock Layers at a Glance

A professionally provisioned enterprise notebook is not secured by a single protective mechanism, but by several independent layers. These must be removed in the correct order, since they build on one another.

**Layer 1 – BIOS Supervisor Password.** Prevents modification of all security-relevant firmware settings. Without access to this layer, all further interventions are blocked.

**Layer 2 – Absolute Persistence Module.** A management agent anchored in the BIOS that survives an operating system reinstallation and reactivates itself.

**Layer 3 – Intel Volume Management Device.** A storage virtualization layer that hides the NVMe SSD from the operating system installer.

**Layer 4 – OPAL Self-Encrypting Drive.** Hardware encryption on the SSD controller that renders the drive completely inaccessible.

The order is not arbitrary. Without BIOS access (Layer 1), neither Absolute Persistence nor VMD can be changed. Without removing the OPAL lock (Layer 4), the SSD remains invisible even after the VMD problem is solved.

---

## 4. Hardware Specification of the Example Device

| Component | Specification |
|---|---|
| Model | Acer TravelMate P216-51-TCO |
| BIOS version | Insyde Corp. V1.20 |
| Processor | Intel Core i5-1335U, 13th generation (Raptor Lake-U) |
| Memory | 16 GB |
| Storage | WD PC SN740 NVMe SED, 512 GB, M.2 2280 |
| Architecture | x86_64, 64-bit |
| TPM | TPM 2.0, present and enabled |
| Security technologies | Intel VMD, TCG OPAL 2.0, Absolute Persistence, Secure Boot, UEFI |

This configuration is representative of the generation of enterprise notebooks shipped since roughly 2022. The technologies covered here appear in comparable form on Lenovo ThinkPad, Dell Latitude, and HP EliteBook devices.

---

## 5. Tools, Software, and Preparation

### 5.1 Required hardware

The notebook to be unlocked is the centerpiece. In addition, a second, fully functional Windows device is required to create installation media and download drivers. At least three USB sticks with 8 GB or more each are required: one for the Windows installation media, one for driver packages, and one for a Linux live system. A Phillips screwdriver is needed to open the bottom cover and read the SSD label to identify the PSID. A smartphone for photographic documentation is strongly recommended, since BIOS screens cannot be captured with a screenshot.

### 5.2 Required software

On the second device, install or download the following: Rufus for creating bootable USB media, the Microsoft Media Creation Tool as a reliable source for a Windows ISO, an Ubuntu 22.04 LTS Desktop ISO for the live system, and optionally 7-Zip for extracting driver archives.

### 5.3 Prerequisite knowledge

The reader should be comfortable navigating the BIOS, bring basic experience with the Linux command line, and understand the concepts of partitioning and file systems. Where specific knowledge is required, it is explained in the glossary (Chapter 17).

---

# Part II – Recovery Step by Step

## 6. Phase 1 – BIOS Access and Supervisor Password

### 6.1 Initial BIOS inspection

The notebook is powered off and then powered on. During the Power-On Self-Test, F2 is pressed repeatedly until the BIOS setup appears. The BIOS of this Acer model line is organized into the tabs Information, Main, Advanced, Security, Boot, and Exit.

### 6.2 Diagnosing the lock

The Security tab reveals the core of the problem:

```
Set Supervisor Password:    [enabled]
Change Supervisor Password: [N/A]
Set HDD0(OPAL) Password:    [enabled]
```

Because a supervisor password is set, all dependent options are locked. Secure Boot, Absolute Persistence, and other settings cannot be changed.

### 6.3 Solution – Setting your own supervisor password

The decisive and surprisingly simple step: many BIOS implementations allow the existing supervisor password to be overwritten by setting your own password, provided you have physical access to the device. This is not a security breach but manufacturer-intended behavior for the rightful owner.

In the Security tab, select "Set Supervisor Password," assign and confirm a new password of your own. After saving with F10 and re-entering the BIOS with the new password, all previously locked options are unlocked.

### 6.4 Verification

After successfully setting the password, the previously locked entries appear editable. The device has thereby lost the first lock layer.

> **Practical note:** If the "Absolute Persistence Module" option remains grayed out even after setting the password, the BIOS password was not correctly overwritten. In that case, repeat the process and make sure the new password is actually active.

---

## 7. Phase 2 – Disabling the Absolute Persistence Module

### 7.1 Background

The Absolute Persistence Module, historically known as Computrace, is an anti-theft and management technology anchored in the BIOS firmware. Its agent is embedded so deeply in the system that it survives a complete operating system reinstallation and automatically re-establishes itself on the next boot.

As long as this module is active, the device cannot be fully decoupled from the original organization.

### 7.2 Disabling it

In the Security tab, locate the "Absolute Persistence Module" entry. The default value on a provisioned device is typically "Enabled."

```
Absolute Persistence Module:   Enabled  →  Disabled
```

The setting is changed to "Disabled" and saved with F10. This step is permanent.

> **Practical note:** Disabling this should happen before all further steps. If Absolute Persistence is only disabled after the OS installation, the agent may already have made configuration changes in the meantime.

---

## 8. Phase 3 – Secure Boot and Boot Configuration

### 8.1 Secure Boot status

In the Boot tab, check the status of Secure Boot. On provisioned devices, it is typically enabled, which prevents booting from unsigned USB media.

### 8.2 Configuration

For reinstallation from a custom medium, Secure Boot is temporarily disabled. In the Boot tab, toggle the corresponding setting off. If needed, "Erase all Secure Boot Settings" can additionally be run in the Security tab. Boot Mode remains set to UEFI. The F12 boot menu is enabled in the Main tab to allow ad hoc booting from USB.

### 8.3 Warning about a common mistake

If Secure Boot is disabled while the original, organization-managed Windows installation is still present, a blue screen with the stop code "INACCESSIBLE BOOT DEVICE" may appear on the next start. The cause is that the existing installation depends on a specific boot configuration. Since the original operating system is going to be removed anyway, this is not a problem — simply boot directly from the USB installation media instead.

---

## 9. Phase 4 – Creating the Installation Media Correctly

### 9.1 A common and consequential mistake

The obvious but wrong approach is to simply copy an ISO file onto a USB stick. The resulting medium is not bootable. Attempting to boot from it produces an error message like:

```
[FAIL] Load failure: [26] Security Violation
```

An ISO is a disk image and must be written to the stick correctly, so that a bootable partition structure is created.

### 9.2 Correct creation with Rufus

On the second device, start Rufus. Select the USB stick, load the ISO via the SELECT button, and use the following settings:

```
Image option:         Standard Windows installation
Partition scheme:     GPT
Target system:        UEFI (non-CSM)
File system:          NTFS
```

After clicking START, the medium is created.

### 9.3 Choosing the ISO source

This is a subtle but consequential point. Certain very recent Windows builds — observed with Windows 10 build 19045.6937 as well as Windows 11 24H2 — force an internet connection and a Microsoft account during initial setup. Combined with this hardware's driver issues, that leads to a hard-to-break infinite loop.

The most reliable source is the official Microsoft Media Creation Tool. It downloads a compatible, stable version that can be set up without a forced online sign-in. This recommendation follows directly from the experience gained during this project.

---

## 10. Phase 5 – Intel VMD Controller

### 10.1 The symptom

When reaching the installer screen "Where do you want to install Windows?", the drive list appears empty. A command prompt, opened with Shift + F10, and the command sequence `diskpart` followed by `list disk`, confirms it: only the connected USB sticks are detected, the internal NVMe SSD is entirely missing.

### 10.2 The cause

Intel processors from the 11th generation onward use Volume Management Device technology. It routes NVMe access through a chipset-managed controller. Without the matching Intel Rapid Storage Technology driver, the SSD remains invisible to the installer.

### 10.3 Solution path A – Loading the VMD driver

The Intel RST VMD driver is downloaded from the Intel support site (package "F6flpy-x64 Intel VMD"). If the package is an executable file, it is extracted with 7-Zip until the INF files are visible. These are copied to a separate USB stick.

During the Windows installation, choose "Load driver" and navigate exactly into the subfolder that contains the INF files. A key stumbling block: Windows does not search subfolders recursively. The innermost folder must be selected directly. After successful detection, the driver appears under a name such as "Intel RST VMD Managed Controller 09AB."

### 10.4 Solution path B – Disabling VMD in the BIOS

The more robust path goes through the BIOS. The "VMD Controller" option is found — and this is a key insight from this project — not in the Advanced tab, where one would initially expect it, but in the Main tab. On some BIOS versions it only becomes visible after pressing Ctrl + S.

```
VMD Controller:   Enabled  →  Disabled
```

After disabling it, the SSD appears directly in the installer without needing to load a driver.

> **Important side effect:** If Windows is installed with VMD active and a driver loaded, it will no longer boot without VMD. The choice between the driver path and disabling VMD must therefore be made before installation.

### 10.5 Experience from this project

In this specific case, even a successfully loaded VMD driver did not result in the SSD being displayed. This was the decisive indicator that a further, deeper lock existed: OPAL encryption.

---

## 11. Phase 6 – Unlocking the OPAL Self-Encrypting Drive

### 11.1 Diagnosis

If the SSD remains invisible in `diskpart` even after resolving the VMD problem, active OPAL hardware encryption is highly likely. The SSD is then locked at the controller level and inaccessible to any operating system.

### 11.2 Verification

In the BIOS, the Security tab confirms the suspicion:

```
Set HDD0(OPAL) Password:    [enabled]
Revert HDD0(OPAL) Device:   [Enter]
```

The presence of a revert option for an OPAL device proves an OPAL-capable, encrypted SSD.

### 11.3 The concept of PSID Revert

Every SSD compliant with the TCG OPAL 2.0 standard carries a Physical Security ID, a 32-character alphanumeric code physically printed on the SSD label. This code can be used to reset the SSD to factory state without knowing the encryption password. The process generates a new cryptographic key, thereby making all previous data irrecoverably inaccessible — a form of secure instant erasure known as Cryptographic Erase.

### 11.4 Identifying the PSID

The notebook is powered off and disconnected from power. After unscrewing the bottom cover, the NVMe SSD in the M.2 slot is exposed. The label is photographed at high resolution and the PSID is noted.

Example:

```
SSD:  WD PC SN740 NVMe SSD SED 512GB
PSID: 04366292729678593939797930064536
```

> **Critical note:** The code must be read exactly. Confusing 0 with O, 6 with B, 5 with S, or 1 with I inevitably leads to a `NOT_AUTHORIZED` error. In the documented project, the revert was rejected on the first attempt for exactly this reason — the last block had been misread as 556 instead of the correct 536.

After reading it, the SSD is reinstalled and the device closed up again.

### 11.5 Preparing the Ubuntu Live USB

Since Windows cannot address the SSD, a Linux live system is used to run the PSID revert. On the second device, download an Ubuntu 22.04 LTS Desktop ISO and write it to a USB stick with Rufus (GPT, UEFI).

### 11.6 Booting Ubuntu Live

The Ubuntu stick is inserted into the Acer. After powering on and pressing F12, select the stick and choose "Try Ubuntu" in the boot menu, not "Install."

### 11.7 Checking SSD detection

In the terminal, check whether Linux sees the SSD:

```bash
sudo fdisk -l
```

If an entry of the form `/dev/nvme0n1` appears with the SSD's model name, the drive is reachable despite active OPAL encryption — the prerequisite for the revert.

### 11.8 Obtaining sedutil

The live Ubuntu does not have a full package repository. sedutil is therefore loaded as a precompiled binary:

```bash
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz
```

### 11.9 Extracting sedutil

```bash
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64
ls
```

In the target folder you'll find the binary `sedutil-cli`.

### 11.10 Querying status

```bash
sudo ./sedutil-cli --query /dev/nvme0n1
```

The output confirms OPAL 2.0 capability and the lock state.

### 11.11 Running the PSID revert

```bash
sudo ./sedutil-cli --PSIDrevert 04366292729678593939797930064536 /dev/nvme0n1
```

### 11.12 Confirming success

On success, the output reads:

```
revertTper completed successfully
```

If `NOT_AUTHORIZED` appears instead, together with `Session start failed rc = 1`, the PSID was misread. Check the label again at high resolution.

### 11.13 Result

After a successful revert, the SSD is fully decrypted, reset to factory state, free of OPAL locks, and ready for a regular operating system installation. All previously existing data is irrecoverably erased.

---

## 12. Phase 7 – Windows Installation and OOBE Bypass

### 12.1 Starting the installation

Remove the Ubuntu stick, insert the Windows installation stick. After restarting and pressing F12, select the Windows medium.

### 12.2 Process

With VMD disabled, the SSD now appears directly. The installation follows the standard path: language selection, "Install now," "I don't have a product key," edition selection (Windows 10 Pro), custom installation, deleting all existing partitions on the internal SSD, and installing onto the freed-up space. Several automatic restarts follow.

### 12.3 The OOBE loop

After the actual installation completes, the Out-of-Box Experience begins. An infinite loop can occur here:

```
"Why did my PC restart?"
```

Every click on "Next" leads to another restart with the identical message. The cause is an attempt to force updates or an online sign-in during setup.

### 12.4 Bypass strategies

Several approaches are available, best tried in this order in practice.

**Physically disconnect the network.** Unplug the LAN cable and restart the computer. Without internet, the update loop often cannot take hold.

**Disable the network interface via command.** Open the command prompt with Shift + F10:

```cmd
netsh interface set interface name="Ethernet" admin=disable
```

**Registry bypass.** Also via the command prompt:

```cmd
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
shutdown /r /t 0
```

**Microsoft account trick.** If an account is still required, a deliberately invalid account (e.g. an obviously wrong email address with any password) can make the sign-in fail, after which Windows offers to create a local account.

**Switching installation media.** If none of the bypasses work, switching to the official Media Creation Tool ISO is the most reliable solution. In the documented project, this was exactly the decisive step: the originally used ISO allowed no bypass, while the Media Creation Tool version subsequently installed without a forced online sign-in.

### 12.5 Setting up a local account

After a successful bypass, a local account is created with a username free of special characters. Privacy settings are configured as desired.

---

## 13. Phase 8 – Driver Installation and Finalization

### 13.1 Initial inventory

After the first login, open Device Manager (Windows + X, Device Manager). Typically, several entries appear under "Other devices" with a yellow exclamation mark, including a "Network controller" — the not-yet-installed Wi-Fi adapter. The wired network adapter (Realtek PCIe GbE) usually already works.

### 13.2 Drivers via Windows Update

With the LAN cable connected, check for updates under Settings, Update & Security, Windows Update. Under "View optional updates" you'll find driver updates. The Intel Corporation driver update typically includes the Wi-Fi driver and should be installed. DTS audio components are optional; an offered firmware update is initially deferred.

### 13.3 Enabling Wi-Fi

After driver installation and a restart, the Wi-Fi adapter (Intel Wi-Fi 6E AX211) appears in Device Manager under network adapters and can be enabled via right-click if needed. In the documented project, the first driver update alone was enough to establish Wi-Fi functionality.

### 13.4 Full driver set

For full functionality — fingerprint sensor, camera, extended touchpad functions — download the complete driver package from the Acer support site by entering the model number.

### 13.5 Activation

The OEM license anchored in the UEFI typically activates automatically once an internet connection is available.

### 13.6 Note on end of support

Windows 10 has lost mainstream support. A corresponding warning appears on the update screen. Functionality is not restricted, but the system no longer receives security updates. For longer-term use, a free upgrade to Windows 11 is recommended, and this device's hardware meets the requirements.

---

# Part III – Reference

## 14. Troubleshooting Matrix

| Symptom | Likely cause | Solution |
|---|---|---|
| BIOS won't allow any changes | Supervisor password active | Set your own supervisor password (Ch. 6) |
| USB stick not bootable | ISO copied directly | Recreate with Rufus (Ch. 9) |
| Security Violation on boot | Secure Boot active | Disable Secure Boot (Ch. 8) |
| INACCESSIBLE BOOT DEVICE | Inconsistent boot configuration | Boot directly from USB or reset Secure Boot |
| SSD invisible in installer | VMD active without driver | Load VMD driver or disable VMD (Ch. 10) |
| SSD still invisible despite VMD fix | OPAL encryption active | PSID revert (Ch. 11) |
| NOT_AUTHORIZED on revert | PSID misread | Re-check the label at high resolution |
| OOBE infinite loop | Forced online sign-in | Disconnect network, bypass, different ISO (Ch. 12) |
| "Just a moment" for over 30 min | Failed update attempts | Hard reset, disconnect internet during OOBE |
| Wi-Fi adapter missing | Driver not installed | Optional updates or Acer driver (Ch. 13) |

---

## 15. Technical Background in Detail

### 15.1 Intel Volume Management Device

VMD was introduced with the 11th Intel generation and bundles NVMe devices under a virtual controller. The technology enables optimized power management, RAID without dedicated hardware, and hot-swap capability. The price of these benefits is dependency on the IRST driver: without it, the storage behind it remains hidden from the operating system. For a plain single-SSD setup with no RAID need, disabling VMD is the simplest solution and comes with no practical downsides.

### 15.2 TCG OPAL 2.0 and self-encrypting drives

The OPAL 2.0 standard from the Trusted Computing Group defines hardware encryption directly on the SSD controller. All data is written encrypted with AES-256; the key remains in the controller. Notably, encryption is always active, even without a password set. A password merely protects access to the key. The PSID revert generates a new key, thereby making all previous data cryptographically inaccessible within seconds. This procedure is simultaneously the fastest and most secure data destruction method modern SSDs offer.

### 15.3 Absolute Persistence and Computrace

Absolute Software offers an endpoint management and anti-theft solution whose agent is anchored in the BIOS. When an operating system starts, the agent is automatically reinstalled via a persistence mechanism, even after a complete reinstallation. Disabling it in the BIOS is therefore the only reliable way to detach the device from this management.

### 15.4 Microsoft Deployment Toolkit and the MININT hostname

A hostname following the MININT-xxxxxx pattern is a characteristic artifact of a deployment via the Microsoft Deployment Toolkit. Microsoft assigns this default name during provisioning; it is normally replaced with the final name after completion. If it remains, this points to a specific deployment configuration.

### 15.5 Windows OOBE and the internet requirement

Since Windows 11 22H2 and newer Windows 10 builds, certain editions force an internet connection and a Microsoft account during initial setup. This requirement can only be bypassed via the procedures documented in Chapter 12. Official Media Creation Tool images tend to be more lenient here and generally allow local accounts without extra effort.

---

## 16. Lessons Learned

The most important insight from this project is the importance of order. The four lock layers build on one another; approaching them in the wrong order leads to failure due to invisible dependencies. First BIOS access, then firmware management, then the storage controller, then SSD encryption.

A second insight concerns the indispensability of physical tools. The PSID can only be obtained by opening the device and reading it from the SSD label. No software tool can read it out. Anyone who cannot or will not open the device hits a hard wall at this point.

Third, it became clear that the choice of installation media is not a minor detail. Unofficial or very recent ISO images cause OOBE problems that do not occur with official Media Creation Tool versions. This seemingly minor difference can be the difference between half an hour and an entire evening.

Fourth, Linux Live proves to be a universal diagnostic and intervention tool. When Windows fails to recognize a device, it is always worth trying a live Linux system, which brings its own drivers and can often address hardware that Windows hides.

Fifth, photographic documentation of every step is of considerable value — for later troubleshooting, for follow-up questions, and not least for producing a guide like this one. BIOS screens cannot be captured with a screenshot; the smartphone is the most important tool here.

Finally, patience is part of the method. Individual steps take longer than expected. Aborting prematurely leads to data corruption or another loop. A realistic time budget of several hours is not an exaggeration, but a prerequisite for a clean result.

---

## 17. Glossary

**AES-256.** Advanced Encryption Standard with a 256-bit key length. A symmetric encryption method used by OPAL SSDs for hardware encryption of user data.

**AHCI.** Advanced Host Controller Interface. A standard for addressing SATA storage devices. Historical alternative to RAID/VMD mode, largely superseded by modern NVMe devices.

**Absolute Persistence.** A management and anti-theft technology anchored in the BIOS from Absolute Software, formerly Computrace. Survives operating system reinstallations.

**BIOS.** Basic Input/Output System. In the broader sense, the firmware that initializes hardware after power-on and starts the boot process. On modern devices, technically a UEFI.

**Boot Mode.** The mode in which the firmware starts the operating system. Modern devices use UEFI; the older Legacy or CSM mode emulates a classic BIOS.

**Bootable medium.** A storage device with a partition structure from which the firmware can start an operating system or an installer. Not created by simply copying an ISO, but by writing it correctly with a tool such as Rufus.

**Computrace.** Historical name for the technology now known as Absolute Persistence.

**Cryptographic Erase.** Secure instant erasure by destroying the encryption key. Makes hardware-encrypted data inaccessible within seconds, without needing to physically overwrite it.

**CSM.** Compatibility Support Module. A UEFI feature that enables booting in classic BIOS mode. Disabled for modern UEFI installations.

**DISM.** Deployment Image Servicing and Management. A Windows command-line tool that, among other things, can embed drivers into a Windows image.

**diskpart.** A Windows command-line tool for managing disks and partitions. Accessible in the installer via Shift + F10.

**DXA.** A unit of measurement in office document formatting; 1440 DXA equals one inch. Not relevant to the end user of this guide, mentioned here only for completeness.

**F6flpy.** Historical name for a driver package loaded manually during Windows installation. The name comes from the F6 key used by older Windows installers.

**Firmware.** Software permanently stored in a hardware component that controls its basic function. BIOS and SSD controller software are examples.

**GPT.** GUID Partition Table. Modern partitioning structure, a prerequisite for UEFI boot. Supersedes the older MBR structure.

**Hostname.** The network name of a computer. A MININT hostname indicates an MDT provisioning.

**IRST.** Intel Rapid Storage Technology. The driver that enables addressing storage devices behind the VMD controller.

**ISO.** A disk image file format containing the complete contents of an optical medium or installation source. Must be written correctly to a bootable medium.

**Live system.** An operating system that runs entirely from a USB stick without being installed. Ubuntu Live is used in this guide for the PSID revert.

**M.2.** A form factor and slot standard for SSDs. The designation 2280 indicates the dimensions in millimeters (22 mm wide, 80 mm long).

**MBR.** Master Boot Record. Older partitioning structure, superseded by GPT.

**MDT.** Microsoft Deployment Toolkit. A tool for automated deployment of Windows installations within organizations.

**NVMe.** Non-Volatile Memory Express. A high-speed protocol for SSDs connected directly via PCIe.

**OEM license.** An operating system license bound to the hardware, stored in the UEFI. Activates automatically after a reinstallation.

**OOBE.** Out-of-Box Experience. The initial setup phase of Windows after the actual installation completes.

**OPAL.** A Trusted Computing Group standard for self-encrypting drives. Defines hardware-side encryption on the SSD controller.

**PCIe.** Peripheral Component Interconnect Express. A high-speed bus over which, among other things, NVMe SSDs are connected.

**POST.** Power-On Self-Test. The hardware self-test immediately after power-on, during which the BIOS can be invoked.

**PSID.** Physical Security ID. A 32-character code on the SSD label used to reset an OPAL SSD to factory state without a password.

**RAID.** Redundant Array of Independent Disks. A method for combining multiple drives. VMD enables RAID without dedicated hardware.

**Revert.** In the OPAL context, resetting an SSD to its unencrypted factory state, triggered via the PSID.

**Rufus.** A tool for creating bootable USB media from ISO files.

**SATA.** Serial ATA. An older interface for storage devices, slower than NVMe.

**sedutil.** An open-source command-line tool for managing OPAL SSDs, including the PSID revert.

**Secure Boot.** A UEFI feature that only allows signed boot media. Must be temporarily disabled to install custom media.

**SED.** Self-Encrypting Drive. An SSD with hardware-side encryption, typically following the OPAL standard.

**Supervisor Password.** The highest-level BIOS password, protecting all settings. Can be overwritten by the rightful owner with a password of their own.

**TCG.** Trusted Computing Group. The body that defines, among other things, the OPAL standard.

**TPM.** Trusted Platform Module. A security chip for storing cryptographic keys. A prerequisite for Windows 11 and for BitLocker.

**UEFI.** Unified Extensible Firmware Interface. The modern successor to the classic BIOS.

**VMD.** Volume Management Device. An Intel technology for virtualizing the storage controller, which hides NVMe SSDs from the operating system without a matching driver.

---

## 18. Command Reference

### Linux (Ubuntu Live)

```bash
# List storage media
sudo fdisk -l

# Download sedutil
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz

# Extract and change into the binary directory
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64

# Query the SSD's OPAL status
sudo ./sedutil-cli --query /dev/nvme0n1

# Run PSID revert (replace PSID with your own code)
sudo ./sedutil-cli --PSIDrevert <PSID> /dev/nvme0n1
```

### Windows OOBE (accessible via Shift + F10)

```cmd
:: Disable network interface
netsh interface set interface name="Ethernet" admin=disable

:: End the OOBE network flow
taskkill /F /IM oobenetworkconnectionflow.exe

:: Registry bypass for the internet requirement
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f

:: Immediate restart
shutdown /r /t 0

:: Check SSD detection
diskpart
list disk
exit
```

### Acer BIOS – Keyboard Shortcuts

| Key | Function |
|---|---|
| F2 | Open BIOS setup |
| F12 | Boot menu |
| F10 | Save and exit |
| F9 | Load setup defaults |
| Ctrl + S | Hidden BIOS options (model-dependent) |

---

## 19. Further Resources

### Official documentation

- Intel Rapid Storage Technology: https://www.intel.com/content/www/us/en/support/articles/000058724/
- Microsoft Media Creation Tool: https://www.microsoft.com/en-us/software-download/windows10
- Acer Support: https://www.acer.com/us-en/support
- Ubuntu Desktop: https://ubuntu.com/download/desktop

### Tools

- Rufus: https://rufus.ie
- sedutil: https://github.com/Drive-Trust-Alliance/sedutil
- 7-Zip: https://www.7-zip.org

### Standards and specifications

- TCG OPAL 2.0 Specification: https://trustedcomputinggroup.org
- Microsoft OOBE Customization: https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/oobe

### Community resources

- Win-Raid Forum (Storage Drivers): https://winraid.level1techs.com
- Acer Community Forum: https://community.acer.com

---

## About This Work

This guide grew out of the complete documentation of a real recovery project. Every step described, every error, and every solution was carried out and recorded on physical hardware. The instructional approach follows the ambition of giving the reader not just a how-to, but transferable understanding.

A printed and digital book edition with identical content is available as a [Release](../../releases) (see the imprint above for the book edition's separate license).

Corrections, additions of further hardware models, and additional procedures are welcome and can be submitted via the associated repository.

---

*End of work*
