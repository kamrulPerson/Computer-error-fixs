# Defective soldered RAM on Fedora: the full story, from Memtest86+ to a working fix

Documented: 2026-12-17
Purpose: a complete record of the problem, every step we took (including the one that failed and how we recovered), and the final working solution, so it can be repeated or debugged later.

---

## Contents

1. [Summary](#1-summary)
2. [The machine](#2-the-machine)
3. [The problem explained](#3-the-problem-explained)
4. [Background concepts](#4-background-concepts)
5. [Overview of the approaches](#5-overview-of-the-approaches)
6. [Timeline: what we did, in order](#6-timeline-what-we-did-in-order)
7. [Stage 1: install and open Memtest86+](#7-stage-1-install-and-open-memtest86)
8. [Stage 2: scan the RAM and read the BadRAM pattern](#8-stage-2-scan-the-ram-and-read-the-badram-pattern)
9. [Stage 3: first fix attempt, GRUB `badram` (FAILED)](#9-stage-3-first-fix-attempt-grub-badram-failed)
10. [Stage 4: recovery from a live system](#10-stage-4-recovery-from-a-live-system)
11. [Stage 5: second fix, kernel `memmap` (WORKED)](#11-stage-5-second-fix-kernel-memmap-worked)
12. [Final state and how to verify](#12-final-state-and-how-to-verify)
13. [Maintenance](#13-maintenance)
14. [Troubleshooting and recovery](#14-troubleshooting-and-recovery)
15. [Removing the workaround](#15-removing-the-workaround)
16. [Checklist for a different laptop](#16-checklist-for-a-different-laptop)
17. [Lessons learned](#17-lessons-learned)
18. [Appendix A: raw Memtest86+ data](#appendix-a-raw-memtest86-data)
19. [Appendix B: command reference](#appendix-b-command-reference)
20. [Appendix C: glossary](#appendix-c-glossary)
21. [Sources](#sources)

---

## 1. Summary

| Item | Detail |
|---|---|
| Problem | The laptop has defective RAM. The RAM is soldered to the board, so it cannot be replaced. |
| Detection | Memtest86+ v9.10 found errors in **one 16KB block**: `0x173498000` to `0x17349bfff` (about 5.8GB into 7.42GB of RAM). |
| Idea | Tell the system never to use that block. Everything else keeps working normally. |
| Attempt 1 | GRUB's `badram` command (`GRUB_BADRAM`). **Failed**: the laptop froze at the ASUS logo on reboot. |
| Recovery | Booted Kali from an external SSD, mounted Fedora's `/boot` partition, deleted the `badram` line from `grub.cfg`. |
| Attempt 2 | Kernel parameter `memmap=16K\$0x173498000`. **Worked**: the block shows as `Reserved` in `/proc/iomem`. |
| Cost | 16KB less usable RAM (not noticeable). |

The one rule to remember: **`memmap` needs the backslash** (`\$`). Without it, the kernel limits RAM to 16KB and the system will not boot.

---

## 2. The machine

| Item | Value |
|---|---|
| Laptop | ASUS laptop |
| CPU | AMD Ryzen 7 4700U with Radeon Graphics (8 cores, 8 threads) |
| RAM | 7.42GB usable, DDR4-3200, soldered (cannot be replaced) |
| SSD | Kingston NVMe `OM8PCP3512F-AB` |
| OS | Fedora 45, kernel `7.2.11-300.fc45.x86_64` |
| Bootloader | GRUB 2.12, UEFI mode |
| Disk layout (internal) | `nvme0n1p1` vfat (EFI), `nvme0n1p2` ext4 (`/boot`), `nvme0n1p3` btrfs (label `fedora`, root) |
| Recovery media | External SSD (`sda`) with Kali and Ubuntu live/installed systems (Ventoy-style multi-partition drive) |

The method came from this gist: https://gist.github.com/baatochan/251a2616aa732c3804fa00e68b89866e (written for a Debian/Ubuntu-style system; we adapted it to Fedora, which uses different command names and paths).

---

## 3. The problem explained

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

### How we know it is a physical defect, not a software issue
Memtest86+ runs from outside the operating system, writes known patterns into memory, and reads them back. It reported errors in a fixed set of addresses, in the same small block, in many different tests and in repeated passes. Errors in the same place across different tests point to a hardware cell problem. (The CPU temperature during the test was 81 to 91°C, which is hot, but the errors did not spread to other addresses as the test went on, so heat alone does not explain them.)

---

## 4. Background concepts

You can skip this section if you already know these terms.

**Physical address.** The real location in RAM, counted in bytes from the start. `0x173498000` is a hexadecimal number meaning about 6.2 billion bytes (roughly 5.8GiB) into memory.

**Memtest86+.** A memory testing program that boots on its own, before the operating system. It tests the RAM directly. Because Linux is not running, it can test almost all of the memory.

**BadRAM pattern.** A compact way to describe bad memory as a list of `address,mask` pairs. The `mask` tells which bits of the address must match. A mask such as `0xffffffffffffc000` means "everything in the 16KB (0x4000-byte) block that starts at this address".

**GRUB.** The boot loader that starts Linux. It has a `badram` command that can mark ranges as bad before the kernel starts.

**UEFI.** The modern firmware that starts the laptop (the older one is BIOS). It reports the memory layout to the boot loader and kernel.

**`memmap=` kernel parameter.** A Linux kernel option that edits the memory map. `memmap=16K$0x173498000` means "reserve 16KB starting at this address".

**BLS (Boot Loader Specification) entries.** On Fedora, each bootable kernel is described by a small text file in `/boot/loader/entries/*.conf`. The line starting `options` holds the kernel parameters.

**`grubby`.** Fedora's tool for changing kernel parameters in those entry files.

**`/etc/kernel/cmdline`.** A file Fedora reads when installing a new kernel, so new kernels keep your parameters.

---

## 5. Overview of the approaches

The gist offers two ways to avoid the bad block on Linux. Here is what we found on this laptop:

| Method | How it works | Result here |
|---|---|---|
| GRUB `badram` (`GRUB_BADRAM` in `/etc/default/grub`) | GRUB removes the bad range from the memory map before the kernel starts. | **Failed.** The laptop hung at the ASUS logo on the next boot. We did not diagnose the exact cause. The conclusion comes from what we observed: with the `badram` line present it did not boot, and with it removed it did. |
| Kernel parameter `memmap=SIZE\$ADDRESS` | The Linux kernel marks the range as reserved. | **Worked.** The gist's author warns that `memmap` does not work on UEFI systems, but it worked on this UEFI laptop. |

---

## 6. Timeline: what we did, in order

1. Read the gist and mapped its steps to Fedora.
2. Installed Memtest86+ with `dnf` and found it had created a boot entry.
3. Made the GRUB menu visible (Fedora hides it by default).
4. Rebooted, opened Memtest86+, set BadRAM mode, ran one full pass, and recorded the pattern.
5. Added `GRUB_BADRAM`, regenerated the GRUB configuration, rebooted. **The laptop froze at the ASUS logo**, even after a forced power off.
6. Booted a live Kali system from an external SSD, mounted the internal `/boot` partition, and deleted the `badram` line from `grub.cfg`.
7. Fedora booted again. We removed `GRUB_BADRAM` from `/etc/default/grub` and regenerated GRUB.
8. Tested `memmap=16K\$0x173498000` for one boot only from the GRUB edit screen. It worked.
9. Made it permanent. `grubby` removed the backslash, so we fixed the entry files with `sed`.
10. Rebooted and verified: `/proc/iomem` shows the block as `Reserved`.

---

## 7. Stage 1: install and open Memtest86+

### 7.1 Install
```bash
sudo dnf install memtest86+
```

### 7.2 Check what was installed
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

### 7.3 Check for the boot entry
```bash
ls /boot/loader/entries/
```
As a normal user this gives `Permission denied`. Use `sudo`:
```bash
sudo ls /boot/loader/entries/
```
The listing included `<machine-id>-0-memtest86+.conf`, so the entry already existed. (Older guides mention `memtest-setup`; it does not exist on Fedora 45 and is not needed.)

### 7.4 Make the GRUB menu visible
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

### 7.5 Open Memtest86+
Reboot. At the GRUB menu choose **Memtest86+** and press Enter. If the menu does not appear, tap **Esc** repeatedly right after the manufacturer logo.

### 7.6 Fallback: USB stick
If the boot entry does not work, write the supplied ISO to a USB drive and boot from it:
```bash
cp /usr/share/memtest86+/memtest86+x64.iso ~/
lsblk                       # find the USB device, for example /dev/sdb
dd if=~/memtest86+x64.iso of=/dev/sdX bs=4M status=progress conv=fsync
```
Replace `sdX` with the USB device. **A wrong device name destroys that device's data.** Then press F12 (or Esc, F2, Del) at startup to choose the USB drive.

---

## 8. Stage 2: scan the RAM and read the BadRAM pattern

### 8.1 Set BadRAM mode (Memtest86+ v9.10)
The gist describes an older menu (`c`, `3`, `3`). In v9.10 the keys are:
1. Press **F1** to open Settings. The menu lists F1 Test selection, F2 Address range, F3 CPU sequencing mode, F4 Error reporting mode, F5 Skip current test, F6 Save results to USB, F10 Exit menu.
2. Press **F4** (Error reporting mode) and choose **BadRAM patterns**.
3. Press **F10** to exit the menu.

The test keeps running while you change settings. Do not restart it.

### 8.2 Read the result
In BadRAM mode the lower part of the screen shows a `badram=` list. In v9.10 the header reads `BadRAM Patterns (excludes tests 0, 3, 8, 11)`. A full pass took about 13 minutes on this machine.

Result on this machine:
- The list started at `0x173498000` and ended at `0x17349bc00`.
- The list did **not** change when the first pass finished or during the following pass, although the error count kept rising (see the table in Appendix A). Later errors were repeats inside the same block.

The roughly 30 entries together cover only addresses from `0x173498000` to `0x17349bfff`. That range is 16KB, aligned to a 16KB boundary, so a single entry covers all of it:

```
0x173498000,0xffffffffffffc000
```

**How to read this entry:** the address is the start of the block. The mask `0xffffffffffffc000` says "the 16KB block (0x4000 bytes) that contains this address".

### 8.3 Photographing the screen
Press **Space** (Scroll Lock) to freeze the display so you can photograph a long list. Press it again to resume.

### 8.4 Stopping Memtest86+
- Press **Esc**. It may need to be held for 3 to 5 seconds, because Memtest86+ only checks the keyboard between test steps.
- If that fails, hold the power button until the screen goes dark. This is safe: Memtest86+ only tests memory and does not write to your disk.

### 8.5 Heat
The CPU reached 85 to 91°C during the test. That is high but expected under a full-load memory test. Keep the vents clear and use a hard flat surface. If it climbs above about 95°C, stop and let the laptop cool.

---

## 9. Stage 3: first fix attempt, GRUB `badram` (FAILED)

### 9.1 What we did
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

### 9.2 What happened
The laptop stayed on the **ASUS logo** and did not reach the GRUB menu or Fedora. Holding the power button to force it off and turning it on again gave the same result.

### 9.3 Diagnosis
- The only change since the last good boot was the `badram` line in `grub.cfg`.
- With the line deleted (Stage 4), the laptop booted normally. So the `badram` line was the cause.
- We did not determine *why* it hangs. One possibility (not confirmed) is that this ASUS UEFI firmware, or GRUB's handling of the UEFI memory map, does not tolerate the command. Another (also not tested) is Secure Boot. Do not retry this method on this laptop.

---

## 10. Stage 4: recovery from a live system

The laptop could not boot, so the `badram` line had to be removed from outside Fedora.

### 10.1 What you need
Any Linux live system on USB or an external SSD (a Fedora, Ubuntu or Kali live image all work). Ubuntu is the safer choice. Kali sometimes refuses to boot with Secure Boot enabled.

### 10.2 Check the boot menu entries
At startup, press Esc (the ASUS boot menu) or F2 (firmware setup). The boot menu showed two entries both named `Fedora (KINGSTON OM8PCP3512F-AB)` and one `Enter Setup`. Both are Fedora on the internal drive; they are two UEFI boot entries for the same install. Both would have read the same bad `grub.cfg`.

### 10.3 Boot the live system and find the Fedora `/boot` partition
Boot the external drive, open a terminal, and run:
```bash
lsblk -f
```
Relevant part of the output on this machine:
```
sda   (external SSD with Kali, Ventoy partitions, data partitions)
nvme0n1
├─nvme0n1p1   vfat   (Fedora EFI)
├─nvme0n1p2   ext4   (Fedora /boot)
└─nvme0n1p3   btrfs  label fedora (Fedora root)
```
**Do not touch `sda`.** That is the live system itself. The internal drive is `nvme0n1`.

### 10.4 Mount `/boot` and remove the line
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

### 10.5 Clean up inside Fedora
This step matters. Without it, the next GRUB regeneration puts the `badram` line back and the laptop hangs again.
```bash
sudo sed -i '/^GRUB_BADRAM/d' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo grep badram /boot/grub2/grub.cfg
```
The last command printed nothing.

**State after this stage:** Fedora boots normally, but the bad block is **not** protected (the workaround is gone).

---

## 11. Stage 5: second fix, kernel `memmap` (WORKED)

### 11.1 The parameter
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

### 11.2 The backslash rule (critical)
GRUB treats `$0x...` as a variable name and removes it. The kernel would then see only `memmap=16K`, which limits usable RAM to 16KB, and the system fails to boot. The backslash tells GRUB to keep the `$`. In the boot entry files the text must read `memmap=16K\$0x173498000`. Once the kernel has started, `/proc/cmdline` shows it without the backslash: `memmap=16K$0x173498000`.

### 11.3 Test it once (nothing saved)
1. Reboot. At the GRUB menu highlight the normal Fedora entry (the one with the kernel version, **not** `0-rescue` and not `Memtest86+`).
2. Press **e**.
3. Find the line starting with `linux`. Go to its end (after `rhgb quiet`).
4. Type a space, then `memmap=16K\$0x173498000`.
5. Press **Ctrl+X**.

If it hangs, hold the power button, turn the laptop on again, and boot normally. Nothing was changed on disk.

After login, verify:
```bash
cat /proc/cmdline | grep -o 'memmap=[^ ]*'
sudo dmesg | grep -i -E "1734|user-defined|user:"
sudo grep -i reserved /proc/iomem | grep -i 1734
```
Expected:
```
memmap=16K$0x173498000
user: [mem 0x0000000173498000-0x000000017349bfff] device reserved
173498000-17349bfff : Reserved
```
All three matched on this machine.

### 11.4 Make it permanent

**Step 1: back up the boot entries.**
```bash
sudo cp -a /boot/loader/entries /root/bls-entries-backup
```

**Step 2: add the parameter to every kernel entry.**
```bash
sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'
```

**Step 3: check the entry files.** `grubby` strips the backslash on this system:
```bash
sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
```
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
Confirm there is exactly one backslash:
```bash
sudo sh -c 'grep -h "^options" /boot/loader/entries/*.conf | grep -o "memmap=[^ ]*" | cat -A'
```
Expected, one line per entry (the final `$` is only the end-of-line marker printed by `cat -A`):
```
memmap=16K\$0x173498000$
```

**Step 4: make future kernel updates keep the parameter.**
```bash
cat /etc/kernel/cmdline 2>/dev/null
```
- If the file already ends with `memmap=16K\$0x173498000`, there is nothing to do. (On this laptop it already did.)
- If it exists without `memmap`, append:
  ```bash
  echo -n ' memmap=16K\$0x173498000' | sudo tee -a /etc/kernel/cmdline
  ```
- If it is missing, create it. **The `root=UUID=...` and `rootflags=subvol=root` values are specific to this laptop (btrfs root).** On another machine take the UUID from `findmnt -no UUID /` and the rest from `cat /proc/cmdline`:
  ```bash
  echo 'root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000' | sudo tee /etc/kernel/cmdline
  ```

**Step 5: reboot normally and verify** (see section 12).

---

## 12. Final state and how to verify

### 12.1 State on this laptop
- `/boot/loader/entries/*.conf` entries end with `memmap=16K\$0x173498000`.
- `/etc/kernel/cmdline` ends with `memmap=16K\$0x173498000`.
- `/etc/default/grub` has no `GRUB_BADRAM`.
- `/boot/grub2/grub.cfg` has no `badram` line.
- After a normal reboot, `/proc/iomem` shows `173498000-17349bfff : Reserved`.

### 12.2 One-line check
```bash
grep -o 'memmap=[^ ]*' /proc/cmdline; sudo grep -i reserved /proc/iomem | grep -i 1734
```
Expected:
```
memmap=16K$0x173498000
173498000-17349bfff : Reserved
```

### 12.3 Check that no `badram` is left anywhere
```bash
sudo grep -ri badram /etc/default/grub /boot/grub2/grub.cfg /boot/efi/EFI/fedora/grub.cfg 2>/dev/null
```
This prints nothing.

---

## 13. Maintenance

- **Memtest86+ will still show the error.** `memmap` is a Linux kernel parameter; Memtest86+ does not read it. Running Memtest86+ from the GRUB menu still reports errors at `0x173498000`. This is normal. Verify the fix with `/proc/iomem`, not Memtest86+. A new Memtest86+ run is only useful for finding **new** bad blocks outside that range.
- **After a kernel update**, check once:
  ```bash
  cat /proc/cmdline | grep -o 'memmap=[^ ]*'
  ```
- **Do not** run `grubby --update-kernel ... --args=memmap...` again. It strips the backslash.
- If Memtest86+ finds a **new** bad block, add another `memmap=<SIZE>\$<START>` to every entry file and to `/etc/kernel/cmdline`.
- The address is a **physical** address. After a BIOS update or a RAM setting change, run Memtest86+ again to confirm the bad block has not moved.
- This only avoids the known bad block. If the RAM degrades over time, repeat the scan. Keep backups of important data.

---

## 14. Troubleshooting and recovery

| Symptom | Likely cause | What to do |
|---|---|---|
| Hangs at the ASUS logo after adding `GRUB_BADRAM` | GRUB `badram` does not work on this firmware | Section 10 (live system, delete the line). Do not retry. |
| Hangs or fails very early after adding `memmap` | Backslash missing, so the kernel limits RAM to 16KB | Recovery Option A below |
| `grub2-editenv` prints `Permission denied` | Run without `sudo` | Use `sudo`. The `disk does not exist` warnings are harmless. |
| `ls /boot/loader/entries` says `Permission denied` | `/boot/loader` is root-only | Use `sudo` |
| `memtest-setup: command not found` | It does not exist on Fedora 45 | Not needed; the boot entry is created automatically |
| GRUB menu never appears | Fedora hides it | Section 7.4, or tap Esc at the logo |
| Esc does nothing in Memtest86+ | Keyboard is only read between test steps | Hold Esc for 3 to 5 seconds, otherwise hold the power button |
| Memtest86+ still shows the bad block after the fix | It ignores `memmap` | Normal. Verify with `/proc/iomem`. |
| `dmesg` shows no `reserved` line for `1734` | The parameter was ignored or mistyped | Check `/proc/cmdline` and the backslash in the entry file |
| Boot entry file shows `memmap=16K$0x...` with no backslash | `grubby` stripped it | Run the fix in section 11.4 step 3 |
| Two `Fedora (KINGSTON...)` entries in the ASUS boot menu | Two UEFI entries for the same install | Pick either; both read the same `grub.cfg` |

### Recovery Option A: fix it in GRUB (one boot only). Try this first.
1. Hold the power button to turn off, then power on.
2. At GRUB, highlight the Fedora entry and press **e**.
3. At the end of the `linux` line, make sure it reads `memmap=16K\$0x173498000`. If it is wrong, fix it, or delete the whole `memmap=...` part.
4. Press **Ctrl+X**.

### Recovery Option B: restore the backed-up entries
```bash
sudo cp -a /root/bls-entries-backup/. /boot/loader/entries/
```

### Recovery Option C: boot a live system
Follow section 10.3 and 10.4, but edit `/mnt/fboot/loader/entries/*.conf` to correct or remove the `memmap=...` text, instead of editing `grub.cfg`:
```bash
sudo sh -c 'grep -H "^options" /mnt/fboot/loader/entries/*.conf'
```
Then unmount and reboot, and unplug the external drive.

---

## 15. Removing the workaround

Use a script file, because the escaping is easy to mistype on the command line:
```bash
cat > /tmp/rmmm.sh <<'EOF'
#!/bin/sh
sed -i 's/ memmap=16K\\\$0x173498000//' /etc/kernel/cmdline
sed -i 's/ memmap=16K\\\$0x173498000//' /boot/loader/entries/*.conf
EOF
sudo sh /tmp/rmmm.sh
```
Check that no `memmap` is left, then reboot:
```bash
sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'
cat /etc/kernel/cmdline
```

---

## 16. Checklist for a different laptop

1. Install Memtest86+ and make the GRUB menu visible (section 7).
2. Run Memtest86+, set **BadRAM patterns** mode (F1, F4), and let at least one full pass finish (section 8).
3. Note every `address,mask` pair. Check that the addresses are in one or a few blocks.
4. Convert each pair to a `memmap` value:
   ```bash
   mask=0xffffffffffffc000
   echo "$(( ((~mask) + 1) / 1024 ))K"
   ```
   This prints `16K`. The start address is the first value of the pair (must be 4KB aligned, ending in `000`). Result: `memmap=16K\$0x173498000`.
5. **Start with the `memmap` method.** Do not use `GRUB_BADRAM` first on a UEFI laptop. It froze this one.
6. Test one boot from the GRUB edit screen (section 11.3). Verify with `/proc/iomem`.
7. Make it permanent (section 11.4). Check the backslash in every entry file.
8. Keep a live USB or external drive ready for recovery.
9. If a laptop has many scattered bad blocks (dozens of separate addresses), this method gets unwieldy and the hardware may be failing more widely. Consider repair or replacement.

---

## 17. Lessons learned

- GRUB's `badram` froze this ASUS laptop at the logo. Do not use it here.
- `memmap` needs the backslash before `$`. Without it the kernel limits RAM to 16KB and boot fails. Recovery Option A (editing the line in GRUB with `e`) fixes this.
- `grubby` strips the backslash. Always check the entry files afterwards.
- Memtest86+ keeps reporting the block as bad even after the fix works. Verify with `/proc/iomem`.
- Always have a live system ready before changing boot settings. A laptop that hangs at the logo cannot fix itself.
- The Fedora commands differ from the gist's Debian/Ubuntu ones: `grub2-mkconfig` (not `update-grub`), `/boot/grub2/grub.cfg`, and BLS entries in `/boot/loader/entries`.
- Test boot changes one boot at a time (GRUB edit screen) before making them permanent.
- Secure Boot was not investigated. If `badram` or `memmap` appears to be ignored on another machine, check whether Secure Boot is affecting GRUB.

---

## Appendix A: raw Memtest86+ data

Memtest86+ v9.10, AMD Ryzen 7 4700U, 7.42GB, DDR4-3200, CAS 22-22-22-52.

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

### Sample failing addresses (seen in the first screenshot)
```
0x00017349a498   (about 5.8GB)
0x0001734998f8
0x0001734980d0
```

### The BadRAM pattern list (address, mask pairs), as shown on screen
The list on screen had 10 lines with 3 pairs each (about 30 pairs). The start addresses, in order, were:
```
0x173498000  0x173498080  0x173498200  0x173498400  0x173498800
0x173498a60  0x173498c00  0x173499010  0x173499230  0x173499400
0x173499840  0x17349a0e0  0x17349a218  0x17349a418  0x17349a800
0x17349b000  0x17349b400  0x17349b800  0x17349b840  0x17349bc00
```
This is a summary of the start addresses I could read from the photos. The masks (the second value of each pair) are not reproduced here, because they are long and some changed slightly between photos as Memtest86+ merged entries. The important facts: **the first entry starts at `0x173498000`, the last starts at `0x17349bc00`, and every entry is inside `0x173498000`-`0x17349bfff`.**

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
| Back up boot entries | `sudo cp -a /boot/loader/entries /root/bls-entries-backup` |
| Add `memmap` (then fix the backslash) | `sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'` |
| Show entry `options` lines | `sudo sh -c 'grep -H "^options" /boot/loader/entries/*.conf'` |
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
| Chroot | Running commands as if a mounted system were the real one (not needed in our final recovery). |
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

## Sources

- Original BadRAM gist: https://gist.github.com/baatochan/251a2616aa732c3804fa00e68b89866e
- All results, errors, addresses and outputs above come from this laptop's own Memtest86+ run and terminal sessions on 2026-12-17.
