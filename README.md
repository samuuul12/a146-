# Permanent disabling of `/data` encryption — Samsung SM-A146M (A14 5G)

> **Final result: SUCCESS.** TWRP now mounts and reads the `/data` partition **without requesting a password**,
> and the Android system boots with the `/data` partition **unencrypted** (plain f2fs).

---

## 1. Device context

| Item | Value |
|---|---|
| Model | SM-A146M / SM-A146B (Galaxy A14 5G) |
| SoC | Exynos s5e8535 |
| Base firmware | Android 14 — `A146MUBU8CXL3` (ZTO) |
| ROM | crDroid 13.1 GSI (Android 17) — https://github.com/Doze-off/crdroid_gsi_treble |
| Recovery | TWRP 3.7.1_12-AshutoshCodeSpace |
| Kernel | 5.15.78-evolucao-v1 (custom, KernelSU Next) |
| AVB | `vbmeta` with **Flags: 3** (verification + hashtree disabled) |
| Product partition | Erased (to make space for the GSI) | ---

## 2. The problem (why TWRP was asking for a password)

The `/data` line in the **fstab** contained encryption flags that caused both Android and
TWRP to treat the partition as encrypted (FBE / file-based encryption):

```
/dev/block/by-name/userdata  /data  f2fs  noatime,nosuid,nodev,discard,usrquota,grpquota,
fsync_mode=nobarrier,reserve_root=32768,resgid=5678,whint_mode=fs-based,inlinecrypt
latemount,wait,check,quota,reservedsize=128M,checkpoint=fs,,fscompress,
fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized+wrappedkey_v0,
metadata_encryption=aes-256-xts:wrappedkey_v0,
keydirectory=/metadata/vold/metadata_encryption
```

Encryption elements present:

- **`fileencryption=...`** → declares FBE (File-Based Encryption) for `/data`
- **`metadata_encryption=...`** → metadata encryption (dm-default-key)
- **`keydirectory=/metadata/vold/...`** → location where keys are stored
- **`inlinecrypt`** (mount option) → hardware-based inline encryption

> **Important note:** modern `fs_mgr` **REJECTS** `encryptable=` (the legacy style).
> Therefore, these flags must be **REMOVED**, not merely replaced. ---

## 3. Where the fstab files are located (key discovery)

There are **two** "live" copies of the fstab, and both needed to be corrected:

### Copy 1 — `vendor_boot` ramdisk (1st boot stage)
- `fstab.s5e8535` (ramdisk root, mode 0640)
- `first_stage_ramdisk/fstab.s5e8535` (mode 0644)

> Used only by the first stage of `init`. It disappears from the root after `switch_root`.

### Copy 2 — `/vendor` partition (2nd stage / `vold`)
- `/vendor/etc/fstab.s5e8535` (**erofs** partition, logical partition)

> Used by `init.s5e8535.rc` at line 611:
> `mount_all /vendor/etc/fstab.${ro.hardware} --late` (triggered by `on late-fs`)
> and by **vold** during the second stage → **must also be corrected**.

### Scan confirmed on the device
After the modification, the `find` command showed only:
- `/vendor/etc/fstab.s5e8535` ← corrected ✓
- `/vendor/etc/fstab.ramplus` ← never read on this device (`ro.hardware=s5e8535`)

---

## 4. Modifications performed

### 4.1 — Patching `vendor_boot.img` (ramdisk)

| Stage | Detail |
|---|---|
| Extraction | `vendor_boot.img` (33,554,432 bytes) extracted from the `AP_...` tar file |
| Unpack | `magiskboot unpack` → 2 ramdisks: `platform` (lz4_legacy) + `dlkm`, plus `dtb` and `bootconfig` |
| Editing | Only the `/data` line in the **2** `fstab.s5e8535` files |
| Size | fstab: **3788 → 3604 bytes**; `RAMDISK_SZ`: 15900677 → 15900564 |
| Repack | `magiskboot repack` → `new_vendor_boot.img` (32 MB, **AVB footer preserved**) |
| Validation | `dtb`/`bootconfig`/`dlkm.cpio` are **byte-for-byte identical**; only the platform fstab was modified; 0 references to crypto |

**`/data` line after patching:**
```
/dev/block/by-name/userdata  /data  f2fs  noatime,nosuid,nodev,discard,usrquota,grpquota,
fsync_mode=nobarrier,reserve_root=32768,resgid=5678,whint_mode=fs-based
latemount,wait,check,quota,reservedsize=128M,checkpoint=fs,,fscompress
```
*(removed: `inlinecrypt`, `fileencryption=...`, `metadata_encryption=...`, `keydirectory=...`)*

### 4.2 — Patching `vendor.img` (erofs)

| Step | Detail |
|---|---|
| Pull | `adb exec-out su -c 'dd if=/dev/block/mapper/vendor'` → **690388992 bytes** (658 MB) |
| Fix | `dd` leaked 174 bytes of status data at the end → `truncate -s 690388992` |
| Extraction | `sudo fsck.erofs --extract=vendor_src --xattrs vendor.img` |
| ⚠️ Xattrs | **Must use `--xattrs`** — otherwise, SELinux labels are not restored (1549 labels) |
| Editing | `vendor_src/etc/fstab.s5e8535`: **4407 → 4223 bytes** |
| Rebuilding | `sudo mkfs.erofs -b4096 -z lz4 -U 5942b9db-3313-555c-ae83-b96d74e27c43 new_vendor.img vendor_src` |
| Result | **453263360 bytes** (fits within the 690388992-byte partition) |

**Kernel compatibility verified:**
- `CONFIG_EROFS_FS=y`, `CONFIG_EROFS_FS_ZIP=y`, `CONFIG_EROFS_FS_XATTR=y`, `CONFIG_EROFS_FS_SECURITY=y`
- New image features: compat `sb_csum mtime xattr_filter`, incompat `lz4_0padding`
- Kernel 5.15.78 **supports `lz4_0padding`** and **never validates `feature_compat`** (only `incompat`) → safe

**New image validation:**
- `fsck.erofs` OK
- Content **identical** to stock **except** for `fstab.s5e8535`
- 1549 SELinux xattrs ✓ · 191 symlinks ✓ · uid/gid


I will soon release the images and scripts I used.
