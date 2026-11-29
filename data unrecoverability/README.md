# Making Data Unrecoverable: Sanitization vs. Physical Destruction

A practical reference for rendering storage media and devices unrecoverable before selling, donating, recycling, or retiring hardware.

At a high level, there are two clean paths:
1. **Data Sanitization:** Hardware-level erase, cryptographic erase, or full-disk overwrite when keeping or reselling a healthy drive/device.
2. **Physical Removal or Destruction:** Pulling the drive out of a device you are parting with, or physically destroying drives that are failing, unresponsive, or headed for scrap/e-waste.

---

## Baseline Rule: Encrypt First

Whenever possible, enable **Full-Disk Encryption (FDE)** from day one (LUKS on Linux, BitLocker on Windows, FileVault on macOS, or built-in encryption on modern phones/tablets).
- **Why it matters:** Flash storage controllers use wear leveling and internal mapping, which can prevent reliable single-file erasure via normal deletion or `fstrim` alone. When FDE is active, wiping encryption keys/headers or running a hardware/cryptographic erase renders existing data unreadable without relying on guesswork.

---

## Path 1: Data Sanitization (For Healthy Drives You Are Reusing or Selling)

Always double-check target device names (`lsblk`, `nvme list`) before running any destructive command.

### 1. Built-In UEFI / BIOS Secure Erase (Best First Choice for Boot/Internal Drives)
Many modern motherboards include a built-in drive wipe tool in firmware:
1. Reboot and enter the **UEFI / BIOS** menu (`F2`, `F12`, `F8`, or `Del` at startup—varies by manufacturer).
2. Open the **Security**, **Storage**, or **Tools** section and locate **Secure Erase** or **NVMe Sanitize**.
3. Select the target drive and run the erase directly from firmware.
4. *(Optional on full-PC handoffs)* Reset UEFI/BIOS settings to defaults and clear TPM keys if selling the whole machine.

### 2. NVMe SSD (`nvme-cli` via Live USB)
Check capabilities and run a sanitize operation from a Linux Live USB:
```bash
# 1. Identify NVMe controllers and namespaces
sudo nvme list

# 2. Check supported sanitize capabilities (e.g., crypto-erase or block-erase)
sudo nvme id-ctrl /dev/nvme0 -H | grep -i sanicap

# 3. Start either crypto-erase or block-erase (pick one supported by the drive)
sudo nvme sanitize /dev/nvme0 -a start-crypto-erase
# OR:
sudo nvme sanitize /dev/nvme0 -a start-block-erase

# 4. Monitor until completion—do NOT power off while running
sudo nvme sanitize-log /dev/nvme0
```

### 3. SATA SSD (`hdparm` via Live USB)
Run against an unmounted SATA drive from a Live USB:
```bash
# 1. Inspect drive security status (look for "not frozen")
sudo hdparm -I /dev/sdX
# If "frozen", suspend (sleep) the system and wake it up, then re-check.

# 2. Set a temporary security password, then run secure erase
sudo hdparm --user-master u --security-set-pass TempPassword /dev/sdX
sudo hdparm --user-master u --security-erase TempPassword /dev/sdX
```
*Note:* If an erase is interrupted and the drive remains locked, `TempPassword` is still set. Do not run `shred` on SSDs—wear leveling prevents targeted block overwrites and wastes write endurance.

### 4. Mechanical HDD (Magnetic Hard Drives)
For spinning magnetic drives, overwriting all sectors from a Live USB works well:
```bash
# Confirm exact target drive first (never guess /dev/sdX)
lsblk

# Overwrite passes + zero-fill (-z)
sudo shred -n 2 -vz /dev/sdX
```

### Quick Verification After Sanitization
- **NVMe:** Confirm `sudo nvme sanitize-log /dev/nvme0` shows the sanitize operation completed rather than in-progress.
- **Block/Raw Check:** Inspect the start of the disk (`sudo hexdump -C -n 512 /dev/sdX`) to confirm old partition/filesystem headers are gone.

---

## Path 2: Physical Removal or Destruction

Choose physical removal or destruction when:
- **Selling a PC without storage:** Remove the NVMe/SATA drive(s) physically and keep them rather than relying on a software wipe for hardware you no longer own.
- **A drive is failing, frozen, or won't complete sanitize commands:** Damaged controllers can fail or leave partial data behind during software erases.
- **Disposing of end-of-life media:** When a drive has no reuse value and is going to scrap/e-waste.

### Practical Safety Notes for Physical Destruction
- **Target the actual storage media:** On SSDs/M.2 drives, target the **NAND flash memory packages** (not just a corner of the circuit board). On HDDs, target the **internal magnetic platters**.
- **Wear basic protection:** Use eye and hand protection (safety glasses and gloves) and work in a controlled area so sharp fragments or debris cannot cause injury.
- **Follow local e-waste rules:** Dispose of shredded/damaged electronics and batteries through proper local e-waste recycling rather than household trash.