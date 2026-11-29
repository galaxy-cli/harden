# Multi-Device Offline KeePassXC Sync

A streamlined, cloud-free workflow for synchronizing KeePassXC databases across multiple devices using LocalSend.

Instead of relying on third-party cloud storage or always-on self-hosted servers, this setup uses local network peer-to-peer transfers, a single **Hub** device, a dedicated staging folder, and KeePassXC's native merge feature—keeping your vault local while cutting down repetitive sync friction.

---

## Core Principles

- **Zero Cloud Footprint:** Your `.kdbx` database never leaves your local network or touches third-party servers.
- **Hub-and-Spoke Clarity:** One primary device acts as the **Hub** so you always know which copy is authoritative before merging or pushing updates.
- **Low-Friction Local Transfers:** Uses LocalSend over your local network instead of manual USB swapping or directory mounting.
- **Merge Over Overwrite:** Uses KeePassXC's native merge feature to combine updates without clobbering records.
- **Sync Is Not Backup:** Keeps separate, periodic offline backups so a bad edit or merge never cascades across devices.

---

## Prerequisites

1. **[KeePassXC](https://keepassxc.org):** Installed on your desktop or laptop computers (compatible mobile clients such as KeePassium, Strongbox, or Keepass2Android can also participate in the workflow).
2. **[LocalSend](https://localsend.org):** Installed on every device you sync (Windows, macOS, Linux, Android, iOS).
3. **Trusted Local Network:** Syncing devices connected to the same trusted local network segment during transfers.
4. **Dedicated Staging Folder:** Create a `SyncStaging` folder on each device so incoming merge files stay separate from general downloads.

---

## Streamlined Sync Workflow

Designate one primary machine as **Device A (Hub)** and treat other machines or phones as **Device B (Spokes)**.

### 1. Edit and Save
Make your password changes on your active device and save the `.kdbx` database. *(Tip: Batch small edits together rather than running a full sync after every single entry.)*

### 2. Send to the Hub via LocalSend
- If you edited on **Device A (Hub)**, send the updated `.kdbx` file to **Device B** when bringing it in sync.
- If you edited on **Device B (Spoke)**, open LocalSend on both devices and send the updated `.kdbx` file to **Device A (Hub)**.

### 3. Stage the Incoming File
Save the received file inside your `SyncStaging` folder as `incoming_merge.kdbx` so it does not clutter your `Downloads` folder or get confused with your live database.

### 4. Merge into the Hub Database
1. Open your main database on **Device A (Hub)**.
2. Go to **Database - Merge from KeePassXC Database...**
3. Select `SyncStaging/incoming_merge.kdbx` and enter the master passphrase.
4. Review the merged result and save the Hub database.

### 5. Mirror Back to Spokes & Clean Up
1. Use LocalSend to send the newly merged database from **Device A (Hub)** back to **Device B** so both copies match.
2. Delete `incoming_merge.kdbx` from `SyncStaging`.

> **On File Deletion & Disk Encryption:** Explicitly shredding temporary `.kdbx` files on modern SSDs is generally unnecessary because `.kdbx` containers are encrypted at rest. Keeping full-disk encryption enabled (such as BitLocker or FileVault) provides strong hardware-level protection.

---

## Best Practices & Guardrails

- **Max Out Passwords Safely:** Because KeePassXC stores your credentials, use long, random passwords up to each service's maximum allowed length (keeping site-specific character or length rules in mind).
- **Use a Consistent Master Passphrase:** Keep the same strong master passphrase across your synced database copies so merges are quick and predictable.
- **Keep Key Files & Hardware Keys Separate:** If you use a key file or hardware key (such as a YubiKey), provision key files locally per device rather than casually sending them during routine database drops.
- **Maintain Periodic Offline Backups:** Before major merges—or on a regular schedule—save a dated backup copy of your Hub `.kdbx` file to an offline drive or separate encrypted backup folder.
- **Pin Frequent Devices in LocalSend:** Add your Hub and regular devices to **Favorites** in LocalSend to speed up local transfers.