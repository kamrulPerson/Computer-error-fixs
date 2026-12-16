# Defective soldered RAM on Fedora: the full story, from Memtest86+ to a working fix

Documented: 2026-12-17
Purpose: a complete record of the problem, every step we took (including the one that failed and how we recovered), and the final working solution, so anyone can repeat it or debug it later. Real terminal outputs from the working session are in Appendix D.

---

## Contents

1. [Summary](#1-summary)
2. [What is verified and what is not](#2-what-is-verified-and-what-is-not)
3. [The machine](#3-the-machine)
4. [The problem explained](#4-the-problem-explained)
5. [Background concepts](#5-background-concepts)
6. [Overview of the approaches](#6-overview-of-the-approaches)
7. [Timeline: what we did, in order](#7-timeline-what-we-did-in-order)
8. [Stage 1: install and open Memtest86+](#8-stage-1-install-and-open-memtest86)
9. [Stage 2: scan the RAM and read the BadRAM pattern](#9-stage-2-scan-the-ram-and-read-the-badram-pattern)
10. [Stage 3: first fix attempt, GRUB `badram` (FAILED)](#10-stage-3-first-fix-attempt-grub-badram-failed)
11. [Stage 4: recovery from a live system](#11-stage-4-recovery-from-a-live-system)
12. [Stage 5: second fix, kernel `memmap` (WORKED)](#12-stage-5-second-fix-kernel-memmap-worked)
13. [Final state and how to verify](#13-final-state-and-how-to-verify)
14. [Maintenance](#14-maintenance)
15. [Troubleshooting and recovery](#15-troubleshooting-and-recovery)
16. [Removing the workaround](#16-removing-the-workaround)
17. [Checklist for a different laptop](#17-checklist-for-a-different-laptop)
18. [Lessons learned](#18-lessons-learned)
19. [Appendix A: raw Memtest86+ data](#appendix-a-raw-memtest86-data)
20. [Appendix B: command reference](#appendix-b-command-reference)
21. [Appendix C: glossary](#appendix-c-glossary)
22. [Appendix D: real outputs from the working session](#appendix-d-real-outputs-from-the-working-session)
23. [Sources](#sources)
24. [Revision notes](#revision-notes)

---

## 1. Summary

| Item | Detail |
|---|---|
| Problem | The laptop has defective RAM. The RAM is soldered to the board, so it cannot be replaced. |
| Detection | Memtest86+ v9.10 found errors in **one 16KB block**: `0x173498000` to `0x17349bfff` (about 5.8GiB into 7.42GB of RAM). |
| Idea | Tell the system never to use that block. Everything else keeps working normally. |
| Attempt 1 | GRUB's `badram` command (`GRUB_BADRAM`). **Failed**: the laptop froze at the ASUS logo on reboot. |
| Recovery | Booted Kali from an external SSD, mounted Fedora's `/boot` partition, deleted the `badram` line from `grub.cfg`. |
| Attempt 2 | Kernel parameter `memmap=16K\$0x173498000`. **Worked**: the block shows as `Reserved` in `/proc/iomem`. |
| Cost | 16KB less usable RAM (not noticeable). |

The one rule to remember: **in the boot entry files, `memmap` needs the backslash (`\$`).** Without it GRUB removes the `$0x...` part. According to the kernel documentation (not tested here, see section 2) the kernel is then left with `memmap=16K`, which limits RAM to 16KB, and the system will not boot.

---

## 2. What is verified and what is not

Read this before trusting any single claim.

| Claim | Status |
|---|---|
| Memtest86+ found errors only in `0x173498000`-`0x17349bfff` | Observed (Memtest86+ screens, earlier session) |
| `GRUB_BADRAM` made the laptop hang at the ASUS logo, and removing it fixed boot | Observed |
| `memmap=16K\$0x173498000` typed once in the GRUB edit screen boots and reserves the block | **Observed and tested** (Appendix D.2) |
| `grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'` writes the parameter **without** the backslash into `/boot/loader/entries/*.conf` | **Observed** (Appendix D.3) |
| The `sed` fix puts exactly one backslash back | **Observed** (Appendix D.3) |
| After a normal reboot the block is `Reserved` in `/proc/iomem` | **Observed** (Appendix D.5) |
| A missing backslash leaves the kernel with `memmap=16K`, which limits RAM to 16KB and breaks boot | From kernel documentation and knowledge of the kernel code. **Not tested on this laptop** (deliberately, to avoid a hang). |
| `/etc/kernel/cmdline` keeps the parameter for future kernels | The file had the correct line. **A real kernel update has not happened yet to confirm it.** |
| Memtest86+ will still report errors at that address after the fix | **Expected, not tested.** Memtest86+ runs before Linux and does not read kernel parameters. |
| Why GRUB `badram` hangs this laptop | **Unknown.** Not diagnosed. Secure Boot was not checked. |

Commands in this document were also dry-run in a temporary directory on a test file (the mask-to-size calculation, the `sed` fix, the removal `sed`, and the `/etc/kernel/cmdline` append). They behaved as described.

---

## 3. The machine

| Item | Value |
|---|---|
| Laptop | ASUS laptop |
| CPU | AMD Ryzen 7 4700U with Radeon Graphics (8 cores, 8 threads) |
| RAM | 7.42GB usable, DDR4-3200, soldered (cannot be replaced) |
| SSD | Kingston NVMe `OM8PCP3512F-AB` |
| OS | Fedora 45, kernel `7.2.11-300.fc45.x86_64` |
| Bootloader | GRUB 2.12, UEFI mode |
| Disk layout (internal) | `nvme0n1p1` vfat (EFI), `nvme0n1p2` ext4 (`/boot`), `nvme0n1p3` btrfs (label `fedora`, root) |
| Recovery media | External SSD (`sda`) with Kali and Ubuntu live/installed systems |

The method comes from this gist: https://gist.github.com/baatochan/251a2616aa732c3804fa00e68b89866e

The gist targets **Manjaro / GRUB-based Linux** (it also has a Windows section). Fedora uses different command names and paths, so we adapted it. The gist describes the `GRUB_BADRAM` method as the recommended one, and `memmap` as an older method that its author believes does not work on UEFI (the author says they might be wrong). **The gist does not give the exact `memmap` syntax or the backslash rule.** The `memmap=SIZE\$ADDRESS` form used here comes from the Linux kernel parameter documentation plus GRUB's rule that `$` must be escaped. It worked on this UEFI laptop.

---

## 4. The problem explained

### What was wrong
One small part of the RAM chips is physically defective. When the computer stores data in that part and reads it back, the data can come back different.

### Why it matters
If Linux puts a program, or part of the kernel, into the bad area, the result can be:
- an application crash (the gist reports browser tabs crashing with memory errors),
- random system crashes,
- corrupted data.

The effect is random because it only happens when the system happens to use the bad area.

### Why not just replace the RAM
The RAM is soldered to the motherboard. There is no slot, so it cannot be swapped.

### Why a software fix is possible
Operating systems let you mark a range of physical memory as "reserved, do not use". If the bad range is small and does not move, the machine runs normally on the rest of the RAM. The bad block here is only 16KB out of 7.42GB.

### Why we think it is a physical defect, not a software issue
Memtest86+ runs from outside the operating system, writes known patterns into memory, and reads them back. It reported errors in the same small block, across several different tests and repeated passes. That points to a hardware problem in those memory cells. (The CPU reached 81 to 91°C during the test, which is hot. The errors stayed inside the same block while the test ran, so heat alone is an unlikely explanation, but this is our interpretation, not something we proved.)

---

## 5. Background concepts

You can skip this section if you already know these terms.

**Physical address.** The real location in RAM, counted in bytes from the start. `0x173498000` is a hexadecimal number meaning about 6.23 billion bytes (5.8GiB) into memory.

**Memtest86+.** A memory testing program that boots on its own, before the operating system. It tests the RAM directly. Because Linux is not running, it can test almost all of the memory.

**BadRAM pattern.** A compact way to describe bad memory as a list of `address,mask` pairs. The `mask` tells which bits of the address must match. A mask such as `0xffffffffffffc000` means "everything in the 16KB (0x4000-byte) block that starts at this address".

**GRUB.** The boot loader that starts Linux. It has a `badram` command that can mark ranges as bad before the kernel starts.

**UEFI.** The modern firmware that starts the laptop (the older one is BIOS). It reports the memory layout to the boot loader and kernel.

**`memmap=` kernel parameter.** A Linux kernel option that edits the memory map. `memmap=16K$0x173498000` means "reserve 16KB starting at this address".

**BLS (Boot Loader Specification) entries.** On Fedora, each bootable kernel is described by a small text file in `/boot/loader/entries/*.conf`. The line starting `options` holds the kernel parameters.

**`grubby`.** Fedora's tool for changing kernel parameters in those entry files.

**`/etc/kernel/cmdline`.** A file Fedora's kernel installation reads, so new kernels keep your parameters.

---

## 6. Overview of the approaches

| Method | How it works | Result here |
|---|---|---|
| GRUB `badram` (`GRUB_BADRAM` in `/etc/default/grub`) | GRUB removes the bad range from the memory map before the kernel starts. | **Failed.** The laptop hung at the ASUS logo on the next boot. The exact cause was not diagnosed. The conclusion comes from what we observed: with the `badram` line present it did not boot, and with it removed it did. |
| Kernel parameter `memmap=SIZE\$ADDRESS` | The Linux kernel marks the range as reserved. | **Worked.** The gist's author doubts that `memmap` works on UEFI systems, but it worked on this UEFI laptop. |

---

## 7. Timeline: what we did, in order

1. Read the gist and mapped its steps to Fedora.
2. Installed Memtest86+ with `dnf` and found it had created a boot entry.
3. Made the GRUB menu visible (Fedora hides it by default).
4. Rebooted, opened Memtest86+, set BadRAM mode, ran one full pass, and recorded the pattern.
5. Added `GRUB_BADRAM`, regenerated the GRUB configuration, rebooted. **The laptop froze at the ASUS logo**, even after a forced power off.
6. Booted a live Kali system from an external SSD, mounted the internal `/boot` partition, and deleted the `badram` line from `grub.cfg`.
7. Fedora booted again. We removed `GRUB_BADRAM` from `/etc/default/grub` and regenerated GRUB.
8. Tested `memmap=16K\$0x173498000` for one boot only from the GRUB edit screen. (First try edited the `0-rescue` entry by mistake, then redone on the normal entry.) It worked.
9. Made it permanent. `grubby` removed the backslash, so we fixed the entry files with `sed`.
10. Rebooted and verified: `/proc/iomem` shows the block as `Reserved`.

---

## 8. Stage 1: install and open Memtest86+

### 8.1 Install
```bash
sudo dnf install memtest86+
```

### 8.2 Check what was installed
```bash
rpm -ql memtest86+
```
Output on this machine:
```
/usr/lib64/memtest86+/memtest86+.kernel-install-plugin
/usr/lib64/memtest86+/memtest86+x64.bin
/usr/lib64/memtest86+/memtest86+x64.efi
/usr/share/doc/memtest86+
/usr/share/doc/memtest86+/README.md
/usr/share/licenses/memtest86+
/usr/share/licenses/memtest86+/LICENSE
/usr/share/memtest86+/memtest86+x64.iso
```
The `.iso` is useful for making a bootable USB stick if the boot entry does not work.

### 8.3 Check for the boot entry
```bash
ls /boot/loader/entries/
```
As a normal user this gives `Permission denied`. Use `sudo`:
```bash
sudo ls /boot/loader/entries/
```
The listing included `<machine-id>-0-memtest86+.conf`, so the entry already existed. (Older guides mention `memtest-setup`; it does not exist on Fedora 45 and is not needed.)

### 8.4 Make the GRUB menu visible
Fedora hides the GRUB menu unless something forces it to show. Make it show for 10 seconds:
```bash
sudo grub2-editenv - unset menu_auto_hide
sudo grub2-editenv - set timeout=10
sudo grub2-editenv - list
```
`list` must show `timeout=10` and no `menu_auto_hide` line. Expected output on this machine:
```
saved_entry=<machine-id>-7.2.11-300.fc45.x86_64
boot_success=1
boot_indeterminate=0
timeout=10
```

**Note:** the first attempt, run without `sudo`, printed `error: cannot open '/boot/grub2/grubenv.new': Permission denied`. The warnings about `disk does not exist` are harmless; the `Permission denied` is what matters. The fix is `sudo`.

### 8.5 Open Memtest86+
Reboot. At the GRUB menu choose **Memtest86+** and press Enter. If the menu does not appear, tap **Esc** repeatedly right after the manufacturer logo.

### 8.6 Fallback: USB stick
If the boot entry does not work, write the supplied ISO to a USB drive and boot from it:
```bash
cp /usr/share/memtest86+/memtest86+x64.iso ~/
lsblk                       # find the USB device, for example /dev/sdb
sudo dd if=~/memtest86+x64.iso of=/dev/sdX bs=4M status=progress conv=fsync
```
Replace `sdX` with the USB device. **A wrong device name destroys that device's data.** Then press F12 (or Esc, F2, Del) at startup to choose the USB drive.

---

## 9. Stage 2: scan the RAM and read the BadRAM pattern

### 9.1 Set BadRAM mode (Memtest86+ v9.10)
The gist describes an older menu. In v9.10 the keys are:
1. Press **F1** to open Settings. The menu lists F1 Test selection, F2 Address range, F3 CPU sequencing mode, F4 Error reporting mode, F5 Skip current test, F6 Save results to USB, F10 Exit menu.
2. Press **F4** (Error reporting mode) and choose **BadRAM patterns**.
3. Press **F10** to exit the menu.

The test keeps running while you change settings. Do not restart it.

### 9.2 Read the result
In BadRAM mode the lower part of the screen shows a `badram=` list. In v9.10 the header reads `BadRAM Patterns (excludes tests 0, 3, 8, 11)`. A full pass took about 13 minutes on this machine.

Result on this machine:
- The list started at `0x173498000` and ended at `0x17349bc00`.
- The list did **not** change when the first pass finished or during the following pass, although the error count kept rising (see Appendix A). Later errors were repeats inside the same block.

The roughly 30 entries together cover only addresses from `0x173498000` to `0x17349bfff`. That range is 16KB, aligned to a 16KB boundary, so a single entry covers all of it:

```
0x173498000,0xffffffffffffc000
```

**How to read this entry:** the address is the start of the block. The mask `0xffffffffffffc000` says "the 16KB block (0x4000 bytes) that contains this address".

### 9.3 Photographing the screen
Press **Space** (Scroll Lock) to freeze the display so you can photograph a long list. Press it again to resume.

### 9.4 Stopping Memtest86+
- Press **Esc**. It may need to be held for 3 to 5 seconds, because Memtest86+ only checks the keyboard between test steps.
- If that fails, hold the power button until the screen goes dark. This is safe: Memtest86+ only tests memory and does not write to your disk.

### 9.5 Heat
The CPU reached 85 to 91°C during the test. That is high but expected under a full-load memory test. Keep the vents clear and use a hard flat surface. If it climbs above about 95°C, stop and let the laptop cool.

---

## 10. Stage 3: first fix attempt, GRUB `badram` (FAILED)

### 10.1 What we did
1. Added the setting to `/etc/default/grub`:
   ```bash
   echo 'GRUB_BADRAM="0x173498000,0xffffffffffffc000"' | sudo tee -a /etc/default/grub
   grep BADRAM /etc/default/grub
   ```
2. Regenerated the GRUB configuration (Fedora's command is `grub2-mkconfig`, not `update-grub`):
   ```bash
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   sudo grep badram /boot/grub2/grub.cfg
   ```
   The last command printed `badram 0x173498000,0xffffffffffffc000`, so the setting was in the file.
3. Rebooted.

### 10.2 What happened
The laptop stayed on the **ASUS logo** and did not reach the GRUB menu or Fedora. Holding the power button to force it off and turning it on again gave the same result.

### 10.3 Diagnosis
- The only change since the last good boot was the `badram` line in `grub.cfg`.
- With the line deleted (Stage 4), the laptop booted normally. So the `badram` line was the cause.
- We did not determine *why* it hangs. Possibilities (none tested): this ASUS firmware or GRUB's handling of the UEFI memory map does not tolerate the command, or Secure Boot is involved. To check Secure Boot on a working system: `mokutil --sb-state` (not run here). Do not retry this method on this laptop.

---

## 11. Stage 4: recovery from a live system

The laptop could not boot, so the `badram` line had to be removed from outside Fedora.

### 11.1 What you need
Any Linux live system on USB or an external SSD (a Fedora, Ubuntu or Kali live image can all work). Some live images, Kali included, may refuse to boot with Secure Boot enabled; if one does not start, try another or check the firmware's Secure Boot setting.

### 11.2 Check the boot menu entries
At startup, press Esc (the ASUS boot menu) or F2 (firmware setup). The boot menu showed two entries both named `Fedora (KINGSTON OM8PCP3512F-AB)` and one `Enter Setup`. Both appear to be Fedora on the internal drive (two UEFI boot entries for the same install), so both would have read the same bad `grub.cfg`.

### 11.3 Boot the live system and find the Fedora `/boot` partition
Boot the external drive, open a terminal, and run:
```bash
lsblk -f
```
Relevant part of the output on this machine:
```
sda   (external SSD with Kali, data partitions)
nvme0n1
├─nvme0n1p1   vfat   (Fedora EFI)
├─nvme0n1p2   ext4   (Fedora /boot)
└─nvme0n1p3   btrfs  label fedora (Fedora root)
```
**Do not touch `sda`.** That is the live system itself. The internal drive is `nvme0n1`.

### 11.4 Mount `/boot` and remove the line
```bash
sudo mkdir -p /mnt/fboot
sudo mount /dev/nvme0n1p2 /mnt/fboot
ls /mnt/fboot
```
The listing must show `grub2`, `loader`, `efi`, and the `vmlinuz-...fc45...` files. If `grub2` is not there, you mounted the wrong partition: `sudo umount /mnt/fboot` and try another.

Then:
```bash
sudo grep -n badram /mnt/fboot/grub2/grub.cfg
sudo sed -i '/^badram/d' /mnt/fboot/grub2/grub.cfg
sudo grep -n badram /mnt/fboot/grub2/grub.cfg
```
On this machine the first `grep` showed `91:badram 0x173498000,0xffffffffffffc000`. The last `grep` must print nothing.

Unmount and reboot, then unplug the external drive when the screen goes dark:
```bash
sudo umount /mnt/fboot
sudo reboot
```

### 11.5 Clean up inside Fedora
This step matters. Without it, the next GRUB regeneration puts the `badram` line back and the laptop hangs again.
```bash
sudo sed -i '/^GRUB_BADRAM/d' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo grep badram /boot/grub2/grub.cfg
```
The last command printed nothing.

**State after this stage:** Fedora boots normally, but the bad block is **not** protected (the workaround is gone).

---

## 12. Stage 5: second fix, kernel `memmap` (WORKED)

### 12.1 The parameter
```
memmap=<SIZE>\$<START_ADDRESS>
```
For this laptop:
```
memmap=16K\$0x173498000
```
- `$` means "mark this range as reserved".
- The start address must be 4KB aligned (it ends in `000`).
- For several bad blocks, add one `memmap=` per block.

### 12.2 The backslash rule (critical)
GRUB treats `$0x...` as a variable name and removes it. The kernel would then get only `memmap=16K`. Per the kernel documentation, a `memmap=nn` with no `@`, `#` or `$` qualifier means "use only the first nn of memory", so RAM would be limited to 16KB and the system would fail to boot. (This failure was not reproduced on purpose.) The backslash tells GRUB to keep the `$`.

- In the GRUB edit screen and in the boot entry files, the text must read `memmap=16K\$0x173498000`.
- Once the kernel has started, `/proc/cmdline` shows it without the backslash: `memmap=16K$0x173498000`. That is correct.

### 12.3 Test it once (nothing saved)
1. Reboot. At the GRUB menu highlight the **normal Fedora entry** (the one with the kernel version, for example `Fedora Linux (7.2.11-300.fc45.x86_64)`). **Not** `0-rescue` and not `Memtest86+`.
2. Press **e**.
3. Check the `linux` line. It must start with `linux ($root)/vmlinuz-7.2.11-300.fc45.x86_64 ...`. If it says `vmlinuz-0-rescue-...`, you opened the rescue entry: press **Esc** and pick the right one.
4. Go to the end of the `linux` line (after `rhgb quiet`).
5. Type a space, then `memmap=16K\$0x173498000`.
6. Press **Ctrl+X**.

If it hangs, hold the power button, turn the laptop on again, and boot normally. Nothing was changed on disk.

After login, verify:
```bash
cat /proc/cmdline | grep -o 'memmap=[^ ]*'
sudo dmesg | grep -i -E "1734|user-defined|user:"
sudo grep -i reserved /proc/iomem | grep -i 1734
```
Expected (real output in Appendix D.2):
```
memmap=16K$0x173498000
user: [mem 0x0000000173498000-0x000000017349bfff] device reserved
173498000-17349bfff : Reserved
```
All three matched on this machine.

### 12.4 Make it permanent

**Step 1: back up the boot entries.**
```bash
sudo cp -a /boot/loader/entries /root/bls-entries-backup
```

**Step 2: add the parameter to every kernel entry.**
```bash
sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'
```

**Step 3: check the entry files.** On this system `grubby` strips the backslash:
```bash
sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
```
Note the `sudo sh -c '...'`. A plain `sudo grep ... /boot/loader/entries/*.conf` fails with `No such file or directory`, because your own shell expands the `*.conf` glob and cannot read that folder.

If the lines end with `memmap=16K$0x173498000` (no backslash), fix them:
```bash
cat > /tmp/fixmm.sh <<'EOF'
#!/bin/sh
for f in /boot/loader/entries/*.conf; do
  sed -i 's/memmap=16K\$0x173498000/memmap=16K\\$0x173498000/' "$f"
done
EOF
sudo sh /tmp/fixmm.sh
```
The script is safe to run twice: once the backslash is there, the pattern no longer matches.

Tip: if you copy commands from a rendered web page or chat, a file name such as `fixmm.sh` can be turned into a link in the pasted text. Check that the file name in your terminal is plain text.

Confirm there is exactly one backslash:
```bash
sudo sh -c 'grep -h "^options" /boot/loader/entries/*.conf | grep -o "memmap=[^ ]*" | cat -A'
```
Expected, one line per entry (the final `$` is only the end-of-line marker printed by `cat -A`):
```
memmap=16K\$0x173498000$
```
If you see `\\$` (two backslashes) or no backslash, do not reboot. Fix the files first.

**Step 4: make future kernel updates keep the parameter.**
```bash
cat /etc/kernel/cmdline 2>/dev/null
```
- If the file already ends with `memmap=16K\$0x173498000`, there is nothing to do. On this laptop it already did. We did not create it ourselves, so `grubby` in step 2 most likely wrote it (not confirmed).
- If it exists without `memmap`, append to the **same line**. Use `sed`, not `echo -n ... | tee -a`: the file normally ends with a newline, so `tee -a` would start a second line and break the command line (tested in a temp file):
  ```bash
  sudo sed -i '1s/$/ memmap=16K\\$0x173498000/' /etc/kernel/cmdline
  cat /etc/kernel/cmdline
  ```
  The output must be a single line ending in `memmap=16K\$0x173498000`.
- If it is missing, create it. **The `root=UUID=...` and `rootflags=subvol=root` values are specific to this laptop (btrfs root).** On another machine take the UUID from `findmnt -no UUID /` and the rest from `cat /proc/cmdline`:
  ```bash
  echo 'root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000' | sudo tee /etc/kernel/cmdline
  ```

**Step 5: reboot normally** (do not press `e`) and verify (section 13).

---

## 13. Final state and how to verify

### 13.1 State on this laptop
- `/boot/loader/entries/*.conf` entries end with `memmap=16K\$0x173498000`.
- `/etc/kernel/cmdline` ends with `memmap=16K\$0x173498000`.
- `/etc/default/grub` has no `GRUB_BADRAM`.
- `/boot/grub2/grub.cfg` has no `badram` line.
- After a normal reboot, `/proc/iomem` shows `173498000-17349bfff : Reserved`.

### 13.2 One-line check
```bash
grep -o 'memmap=[^ ]*' /proc/cmdline; sudo grep -i reserved /proc/iomem | grep -i 1734
```
Expected:
```
memmap=16K$0x173498000
173498000-17349bfff : Reserved
```

### 13.3 Check that no `badram` is left anywhere
```bash
sudo grep -ri badram /etc/default/grub /boot/grub2/grub.cfg /boot/efi/EFI/fedora/grub.cfg 2>/dev/null
```
This prints nothing.

---

## 14. Maintenance

- **Memtest86+ is expected to still show the error.** `memmap` is a Linux kernel parameter; Memtest86+ runs before Linux and does not read it. We did not re-run Memtest86+ after the fix, so this is an expectation, not an observation. Verify the fix with `/proc/iomem`, not Memtest86+. A new Memtest86+ run is only useful for finding **new** bad blocks outside that range.
- **After a kernel update**, check once (no kernel update has happened since the fix, so this is untested):
  ```bash
  cat /proc/cmdline | grep -o 'memmap=[^ ]*'
  ```
- **Do not** run `grubby --update-kernel ... --args=memmap...` again without re-checking the entry files. It strips the backslash.
- If Memtest86+ finds a **new** bad block, add another `memmap=<SIZE>\$<START>` to every entry file and to `/etc/kernel/cmdline`.
- The address is a **physical** address. After a BIOS update or a RAM setting change, run Memtest86+ again to confirm the bad block has not moved.
- This only avoids the known bad block. If the RAM degrades over time, repeat the scan. Keep backups of important data.

---

## 15. Troubleshooting and recovery

| Symptom | Likely cause | What to do |
|---|---|---|
| Hangs at the ASUS logo after adding `GRUB_BADRAM` | Observed with GRUB `badram` on this laptop; exact cause unknown | Section 11 (live system, delete the line). Do not retry. |
| Hangs or fails very early after adding `memmap` | Backslash probably missing, so GRUB dropped `$0x...` | Recovery Option A below |
| `grub2-editenv` prints `Permission denied` | Run without `sudo` | Use `sudo`. The `disk does not exist` warnings are harmless. |
| `ls /boot/loader/entries` says `Permission denied` | `/boot/loader` is root-only | Use `sudo` |
| `sudo grep ... /boot/loader/entries/*.conf` says `No such file or directory` | Your shell expands the glob, not root | `sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'` |
| `memtest-setup: command not found` | It does not exist on Fedora 45 | Not needed; the boot entry is created automatically |
| GRUB menu never appears | Fedora hides it | Section 8.4, or tap Esc at the logo |
| Esc does nothing in Memtest86+ | Keyboard is only read between test steps | Hold Esc for 3 to 5 seconds, otherwise hold the power button |
| Memtest86+ still shows the bad block after the fix | Expected: it does not read `memmap` | Verify with `/proc/iomem` |
| `dmesg` shows no `reserved` line for `1734` | The parameter was ignored or mistyped | Check `/proc/cmdline` and the backslash in the entry file |
| Entry file shows `memmap=16K$0x...` with no backslash | `grubby` stripped it | Run the fix in section 12.4 step 3 |
| The editor shows `vmlinuz-0-rescue-...` | You opened the rescue entry | Press Esc and pick the entry with the kernel version |
| Two `Fedora (KINGSTON...)` entries in the ASUS boot menu | Two UEFI entries, apparently for the same install | Pick either |

### Recovery Option A: fix it in GRUB (one boot only). Try this first.
1. Hold the power button to turn off, then power on.
2. At GRUB, highlight the Fedora entry and press **e**.
3. At the end of the `linux` line, make sure it reads `memmap=16K\$0x173498000`. If it is wrong, fix it, or delete the whole `memmap=...` part.
4. Press **Ctrl+X**.

### Recovery Option B: restore the backed-up entries
If you can boot (for example via Option A):
```bash
sudo cp -a /root/bls-entries-backup/. /boot/loader/entries/
```

### Recovery Option C: boot a live system
Follow sections 11.3 and 11.4, but edit `/mnt/fboot/loader/entries/*.conf` to correct or remove the `memmap=...` text, instead of editing `grub.cfg`:
```bash
sudo sh -c 'grep -H "^options" /mnt/fboot/loader/entries/*.conf'
```
Then unmount and reboot, and unplug the external drive.

---

## 16. Removing the workaround

Use a script file, because the escaping is easy to mistype on the command line:
```bash
cat > /tmp/rmmm.sh <<'EOF'
#!/bin/sh
sed -i 's/ memmap=16K\\\$0x173498000//' /etc/kernel/cmdline
sed -i 's/ memmap=16K\\\$0x173498000//' /boot/loader/entries/*.conf
EOF
sudo sh /tmp/rmmm.sh
```
(The removal pattern was tested on a sample line in a temp file.) Check that no `memmap` is left, then reboot:
```bash
sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
cat /etc/kernel/cmdline
```

---

## 17. Checklist for a different laptop

1. Install Memtest86+ and make the GRUB menu visible (section 8).
2. Run Memtest86+, set **BadRAM patterns** mode (F1, F4), and let at least one full pass finish (section 9).
3. Note every `address,mask` pair. Check that the addresses are in one or a few blocks.
4. Convert each pair to a `memmap` value:
   ```bash
   mask=0xffffffffffffc000
   echo "$(( ((~mask) + 1) / 1024 ))K"
   ```
   This prints `16K` (tested). The start address is the first value of the pair (must be 4KB aligned, ending in `000`). Result: `memmap=16K\$0x173498000`.
5. **Start with the `memmap` method.** Do not use `GRUB_BADRAM` first on a UEFI laptop. It froze this one.
6. Test one boot from the GRUB edit screen (section 12.3). Verify with `/proc/iomem`.
7. Make it permanent (section 12.4). Check the backslash in every entry file.
8. Keep a live USB or external drive ready for recovery.
9. If a laptop has many scattered bad blocks (dozens of separate addresses), this method gets unwieldy and the hardware may be failing more widely. Consider repair or replacement.

---

## 18. Lessons learned

- GRUB's `badram` froze this ASUS laptop at the logo. Do not use it here.
- `memmap` needs the backslash before `$` in the GRUB edit screen and in the boot entry files.
- `grubby` strips the backslash from the entry files. Always check them afterwards.
- Check which entry you are editing. The `0-rescue` entry looks almost identical to the normal one.
- Under `sudo`, a `*.conf` glob in `/boot/loader/entries` is expanded by your own shell. Use `sudo sh -c '...'`.
- Memtest86+ is expected to keep reporting the block even after the fix works. Verify with `/proc/iomem`.
- Always have a live system ready before changing boot settings. A laptop that hangs at the logo cannot fix itself.
- The Fedora commands differ from the gist's Manjaro ones: `grub2-mkconfig` (not `update-grub`), `/boot/grub2/grub.cfg`, and BLS entries in `/boot/loader/entries`.
- Test boot changes one boot at a time (GRUB edit screen) before making them permanent.
- Secure Boot was not investigated.

---

## Appendix A: raw Memtest86+ data

Memtest86+ v9.10, AMD Ryzen 7 4700U, 7.42GB, DDR4-3200, CAS 22-22-22-52.
(Transcribed from photos in an earlier session; not re-checked when this document was revised.)

### Progress and error counts
| Moment | Pass | Test | Errors | CPU temp |
|---|---|---|---|---|
| Early, Settings menu open | 11% | Test at 46% | 284 | 85°C |
| Early | 17% | Test #5 (81%), testing 6GB-7GB | 1469 | 81 to 85°C |
| End of the first pass | 97% | Test #10 (12%), bit fade | 3805 | 54 to 91°C |
| Start of the second pass (first pass complete, 13:10 elapsed) | 1% | Test #3 (68%), testing 4GB-5GB | 3847 | 79 to 91°C |
| Second pass | 3% | Test #4 (76%), testing 5GB-6GB | 4250 | 87 to 91°C |
| Second pass | 17% | Test #5 (81%), testing 6GB-7GB | 6340 | 65 to 91°C |

The error count rose over time, but the BadRAM list stayed the same. All errors were repeats in the same 16KB block.

### Sample failing addresses
```
0x00017349a498   (about 5.8GiB)
0x0001734998f8
0x0001734980d0
```

### The BadRAM pattern list (start addresses)
The list on screen had about 30 `address,mask` pairs. The start addresses, in order:
```
0x173498000  0x173498080  0x173498200  0x173498400  0x173498800
0x173498a60  0x173498c00  0x173499010  0x173499230  0x173499400
0x173499840  0x17349a0e0  0x17349a218  0x17349a418  0x17349a800
0x17349b000  0x17349b400  0x17349b800  0x17349b840  0x17349bc00
```
The masks (the second value of each pair) are not reproduced here. The important facts: **the first entry starts at `0x173498000`, the last starts at `0x17349bc00`, and every entry is inside `0x173498000`-`0x17349bfff`.**

### The consolidated entry used for the fix
```
0x173498000,0xffffffffffffc000
```
This covers the whole 16KB block `0x173498000`-`0x17349bfff`.

### Memtest86+ test names seen
- Test #3: Bus stress, R/W turnaround, random
- Test #4: Moving inversions, 1s and 0s
- Test #5: Moving inversions, random (AVX2)
- Test #10: Bit fade test (0s, 1s, random)

The BadRAM list in v9.10 excludes tests 0, 3, 8 and 11, as the screen header states.

---

## Appendix B: command reference

| Purpose | Command |
|---|---|
| Install Memtest86+ | `sudo dnf install memtest86+` |
| List package files | `rpm -ql memtest86+` |
| List boot entries | `sudo ls /boot/loader/entries/` |
| Show GRUB menu 10 s | `sudo grub2-editenv - unset menu_auto_hide` and `sudo grub2-editenv - set timeout=10` |
| Show GRUB env | `sudo grub2-editenv - list` |
| Regenerate GRUB config (Fedora) | `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` |
| Look for a `badram` line | `sudo grep -n badram /boot/grub2/grub.cfg` |
| Identify disks and partitions | `lsblk -f` |
| Is the system UEFI or BIOS | `[ -d /sys/firmware/efi ] && echo UEFI \|\| echo BIOS` |
| Secure Boot state | `mokutil --sb-state` |
| Back up boot entries | `sudo cp -a /boot/loader/entries /root/bls-entries-backup` |
| Add `memmap` (then fix the backslash) | `sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'` |
| Show entry `options` lines | `sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'` |
| Show what grubby knows | `sudo grubby --info=ALL \| grep -E '^(kernel\|args)'` |
| Show running kernel parameters | `cat /proc/cmdline` |
| Confirm the reserved block | `sudo grep -i reserved /proc/iomem \| grep -i 1734` |
| Kernel log lines for the block | `sudo dmesg \| grep -i 1734` |
| Root filesystem UUID | `findmnt -no UUID /` |
| Mask to size (KB) | `mask=0xffffffffffffc000; echo "$(( ((~mask) + 1) / 1024 ))K"` |

---

## Appendix C: glossary

| Term | Meaning |
|---|---|
| BadRAM | A way of describing defective memory as `address,mask` pairs. |
| BLS | Boot Loader Specification, the format of `/boot/loader/entries/*.conf`. |
| ESP / EFI partition | The small FAT partition holding UEFI boot files. |
| GRUB | The boot loader that starts Linux. |
| `grubby` | Fedora tool that edits kernel parameters in boot entries. |
| Live system | A Linux system booted from USB or external drive, used for repairs. |
| Mask | In BadRAM, which address bits must match. `0xffffffffffffc000` means a 16KB block. |
| `memmap=` | Kernel parameter that edits the memory map (here: reserve a range). |
| Memtest86+ | A standalone memory-testing program. |
| Physical address | The real byte position in RAM. |
| Reserved | A memory range the kernel will not use. |
| Secure Boot | A UEFI feature that only allows signed boot software. Not investigated here. |
| UEFI | The modern computer firmware (replaces BIOS). |

---

## Appendix D: real outputs from the working session

Everything below was copied from the terminal on 2026-12-17. The `sci_fur@dzo` prompt is the user's.

### D.1 Clean state before the test
```
$ cat /proc/cmdline
BOOT_IMAGE=(hd0,gpt2)/vmlinuz-7.2.11-300.fc45.x86_64 root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet
$ grep -ri badram /etc/default/grub /boot/grub2/grub.cfg /boot/efi/EFI/fedora/grub.cfg 2>/dev/null
$
```
No `memmap`, no `badram`.

### D.2 One-time test (parameter typed in the GRUB edit screen, normal entry)
Line typed at the end of the `linux` line:
```
... ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000
```
After booting with Ctrl+X:
```
$ cat /proc/cmdline | grep -o 'memmap=[^ ]*'
memmap=16K$0x173498000
$ sudo dmesg | grep -i -E "1734|user-defined|user:"
[    0.000000] Command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-7.2.11-300.fc45.x86_64 root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000
[    0.000000] user-defined physical RAM map:
[    0.000000] user: [mem 0x0000000000000000-0x000000000009ffff] System RAM
[    0.000000] user: [mem 0x00000000000a0000-0x00000000000fffff] device reserved
[    0.000000] user: [mem 0x0000000000100000-0x0000000009bfefff] System RAM
[    0.000000] user: [mem 0x0000000009bff000-0x0000000009ffffff] device reserved
[    0.000000] user: [mem 0x000000000a000000-0x000000000a1fffff] System RAM
[    0.000000] user: [mem 0x000000000a200000-0x000000000a20ffff] ACPI NVS
[    0.000000] user: [mem 0x000000000a210000-0x00000000c837efff] System RAM
[    0.000000] user: [mem 0x00000000c837f000-0x00000000c8382fff] ACPI data
[    0.000000] user: [mem 0x00000000c8383000-0x00000000cb259fff] System RAM
[    0.000000] user: [mem 0x00000000cb25a000-0x00000000cc746fff] device reserved
[    0.000000] user: [mem 0x00000000cc747000-0x00000000cc798fff] ACPI data
[    0.000000] user: [mem 0x00000000cc799000-0x00000000cc941fff] ACPI NVS
[    0.000000] user: [mem 0x00000000cc942000-0x00000000cd1fefff] device reserved
[    0.000000] user: [mem 0x00000000cd1ff000-0x00000000cdffffff] System RAM
[    0.000000] user: [mem 0x00000000ce000000-0x00000000cfffffff] device reserved
[    0.000000] user: [gap 0x00000000d0000000-0x00000000efffffff]
[    0.000000] user: [mem 0x00000000f0000000-0x00000000f7ffffff] device reserved
[    0.000000] user: [gap 0x00000000f8000000-0x00000000fcffffff]
[    0.000000] user: [mem 0x00000000fd000000-0x00000000ffffffff] device reserved
[    0.000000] user: [mem 0x0000000100000000-0x0000000173497fff] System RAM
[    0.000000] user: [mem 0x0000000173498000-0x000000017349bfff] device reserved
[    0.000000] user: [mem 0x000000017349c000-0x000000020f33ffff] System RAM
[    0.000000] user: [mem 0x000000020f340000-0x00000002501fffff] device reserved
[    0.005950] PM: hibernation: Registered nosave memory: [mem 0x173498000-0x17349bfff]
[    0.012359] node 0: [mem 0x0000000100000000-0x0000000173497fff]
[    0.012360] node 0: [mem 0x000000017349c000-0x000000020f33ffff]
[    0.026619] Kernel command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-7.2.11-300.fc45.x86_64 root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000
[    0.281929] e820: register RAM buffer resource [mem 0x173498000-0x173ffffff]
[    0.317346] pcieport 0000:00:02.2: PME: Signaling with IRQ 38
$ sudo grep -i reserved /proc/iomem | grep -i 1734
173498000-17349bfff : Reserved
```
The key lines: `System RAM` ends at `0x173497fff`, then `0x173498000-0x17349bfff` is `device reserved`, then `System RAM` resumes at `0x17349c000`.

### D.3 Making it permanent: what `grubby` did, and the fix
```
$ sudo cp -a /boot/loader/entries /root/bls-entries-backup
$ sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'
$ sudo grubby --info=ALL | grep -E '^(kernel|args)'
kernel="/boot/vmlinuz-7.2.11-300.fc45.x86_64"
args="ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000"
kernel="/boot/vmlinuz-0-rescue-702ccbc4cf5546789041e4de293f09ad"
args="ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000"
kernel="/boot/memtest86+x64.efi"
args=""
```
A plain user cannot read the entry files, and `sudo grep` with a glob fails:
```
$ grep -h '^options' /boot/loader/entries/*.conf
grep: /boot/loader/entries/*.conf: Permission denied
$ sudo grep -h '^options' /boot/loader/entries/*.conf
grep: /boot/loader/entries/*.conf: No such file or directory
```
Run the glob inside a root shell. The result shows **no backslash** after `grubby`:
```
$ sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
/boot/loader/entries/702ccbc4cf5546789041e4de293f09ad-0-rescue.conf:options root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000
/boot/loader/entries/702ccbc4cf5546789041e4de293f09ad-7.2.11-300.fc45.x86_64.conf:options root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K$0x173498000
```
After the `sed` fix (section 12.4 step 3), the backslash is back:
```
$ sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
/boot/loader/entries/702ccbc4cf5546789041e4de293f09ad-0-rescue.conf:options root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000
/boot/loader/entries/702ccbc4cf5546789041e4de293f09ad-7.2.11-300.fc45.x86_64.conf:options root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000
$ sudo sh -c 'grep -h "^options" /boot/loader/entries/*.conf | grep -o "memmap=[^ ]*" | cat -A'
memmap=16K\$0x173498000$
memmap=16K\$0x173498000$
```
Exactly one backslash per entry.

### D.4 Future kernels
```
$ cat /etc/kernel/cmdline 2>/dev/null
root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000
```
The file already had the parameter with the backslash, so nothing was added.

### D.5 After the final normal reboot
```
$ cat /proc/cmdline | grep -o 'memmap=[^ ]*'
memmap=16K$0x173498000
$ sudo grep -i reserved /proc/iomem | grep -i 1734
173498000-17349bfff : Reserved
```

---

## Sources

- Original BadRAM gist (Manjaro/GRUB, written by baatochan): https://gist.github.com/baatochan/251a2616aa732c3804fa00e68b89866e
- Linux kernel documentation, `memmap=` parameter (for the `$` form and the behaviour of `memmap=nn` without a qualifier). Not re-fetched during this revision; check the current kernel-parameters documentation if you need to rely on it.
- All results, errors, addresses and outputs above come from this laptop's own Memtest86+ run and terminal sessions on 2026-12-17.

---

## Revision notes

Changes from the first version of this document:

- The gist targets Manjaro, not Debian/Ubuntu, and does **not** give the `memmap` syntax or the backslash rule. Section 3 and Sources now say so.
- Added section 2 (verified vs not verified). Marked as untested: what a missing backslash does at boot, whether `/etc/kernel/cmdline` keeps the parameter after a real kernel update, and that Memtest86+ still reports the block after the fix.
- Section 12.4 step 4: replaced the `echo -n ... | tee -a` append with `sed`. The old command put the parameter on a second line when the file ended with a newline (tested in a temp file).
- Noted that `/etc/kernel/cmdline` probably got its line from `grubby` (not confirmed).
- Section 8.6: `dd` needs `sudo`.
- Added the `sudo` + glob pitfall, the rescue-entry pitfall, and the copy-paste link tip.
- Address unit: 0x173498000 is about 5.8GiB (6.23GB decimal). The first version mixed GB and GiB.
- Softened claims about the cause of the `badram` hang and the Kali Secure Boot remark, and removed the unverified "Ventoy" detail.
- Added Appendix D with the real outputs, and `mokutil --sb-state` as an untested way to check Secure Boot.
- Appendix A data was transcribed from photos in an earlier session and was not re-checked.
