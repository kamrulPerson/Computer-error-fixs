# Fedora bad soldered RAM: full solution (memmap method)

Machine: ASUS laptop (Ryzen 7 4700U), Fedora 45, kernel 7.2.11, GRUB 2.12, UEFI.
Problem: defective soldered RAM that cannot be replaced.
Result: the kernel is told to never use the bad 16KB block, so random crashes from that block are avoided.

Bad block found by Memtest86+ v9.10:

```
0x173498000 - 0x17349bfff   (16KB, one block only)
```

Original BadRAM pattern from Memtest86+ (for reference): entries from `0x173498000` to `0x17349bc00`. All of them fit inside the 16KB block above, so one `memmap` entry covers them.

---

## 1. What worked and what did not

| Method | Result |
|---|---|
| `GRUB_BADRAM="0x173498000,0xffffffffffffc000"` (GRUB `badram` command) | **Failed.** The laptop hung at the ASUS logo. This UEFI firmware does not work with GRUB's `badram`. Do not try it again. |
| Kernel parameter `memmap=16K\$0x173498000` | **Worked.** The block shows as Reserved in `/proc/iomem`. |

---

## 2. Find the bad memory (already done)

```bash
sudo dnf install memtest86+
```

Make the GRUB menu visible so you can pick the Memtest86+ entry:

```bash
sudo grub2-editenv - unset menu_auto_hide
sudo grub2-editenv - set timeout=10
sudo grub2-editenv - list
```

`list` should show `timeout=10` and no `menu_auto_hide` line.

Reboot, choose Memtest86+, and run it. In Memtest86+ v9.10 press `F1` for settings, then `F4` (Error reporting mode) and choose **BadRAM patterns**. Let one full pass finish. Note the range of every failing block.

If Esc does not exit Memtest86+, hold it for 3 to 5 seconds. If that fails, hold the power button (safe: Memtest86+ only tests RAM).

---

## 3. The `memmap` format

```
memmap=<SIZE>\$<START_ADDRESS>
```

- `$` means "mark this range as reserved".
- The backslash `\` is required. Without it GRUB treats `$0x...` as a variable and removes it. The kernel then sees only `memmap=16K`, which limits RAM to 16KB and breaks boot.
- The start address must be 4KB aligned (it ends in `000`). `0x173498000` is.
- For this laptop: `memmap=16K\$0x173498000`.
- For more bad blocks, add more `memmap=` parameters, one per block.

### Convert a BadRAM pattern into a memmap value (any laptop)

Memtest86+ gives pairs `address,mask`. The start is the address. The size is the inverse of the mask:

```bash
mask=0xffffffffffffc000
echo "$(( ((~mask) + 1) / 1024 ))K"
```

This prints `16K`. So `0x173498000,0xffffffffffffc000` becomes `memmap=16K\$0x173498000`.

---

## 4. Test it once (temporary, nothing saved)

1. Reboot.
2. At the GRUB menu, highlight the normal Fedora entry (the one with the kernel version, **not** `0-rescue`). Press `e`.
3. Go to the end of the line that starts with `linux`, after `rhgb quiet`.
4. Type a space, then `memmap=16K\$0x173498000`.
5. Press `Ctrl+X`.

Verify after login:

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

---

## 5. Make it permanent

Back up the boot entries first:

```bash
sudo cp -a /boot/loader/entries /root/bls-entries-backup
```

Add the parameter to all kernels:

```bash
sudo grubby --update-kernel=ALL --args='memmap=16K\$0x173498000'
```

**Known problem:** `grubby` removes the backslash. Check the entry files:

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

Expected output, one line per entry:

```
memmap=16K\$0x173498000$
```

(The final `$` is only the end-of-line marker from `cat -A`.)

Make future kernel updates keep the parameter:

```bash
cat /etc/kernel/cmdline 2>/dev/null
```

If the file is empty or missing, create it. **The `root=UUID=...` and `rootflags=subvol=root` values are specific to this laptop (btrfs root).** On another machine get the UUID with `findmnt -no UUID /` and copy the rest from `cat /proc/cmdline`:

```bash
echo 'root=UUID=2e4a7caf-b3ac-4f06-aa18-746289ec265c ro rootflags=subvol=root rhgb quiet memmap=16K\$0x173498000' | sudo tee /etc/kernel/cmdline
```

If it already has a line without `memmap`, append the parameter:

```bash
echo -n ' memmap=16K\$0x173498000' | sudo tee -a /etc/kernel/cmdline
```

(On this laptop the file already contained the correct line.)

Reboot normally and verify:

```bash
sudo reboot
```

Quick check (one line):

```bash
grep -o 'memmap=[^ ]*' /proc/cmdline; sudo grep -i reserved /proc/iomem | grep -i 1734
```

Expected:

```
memmap=16K$0x173498000
173498000-17349bfff : Reserved
```

---

## 6. Final state on this laptop

- `/boot/loader/entries/*.conf` entries end with `memmap=16K\$0x173498000`.
- `/etc/kernel/cmdline` ends with `memmap=16K\$0x173498000`.
- After a normal reboot, `/proc/iomem` shows `173498000-17349bfff : Reserved`.

---

## 7. Maintenance

- **Memtest86+ will still show the error.** `memmap` is a Linux kernel parameter, and Memtest86+ does not read it. Running Memtest86+ from the GRUB menu will still report errors at `0x173498000`. This is normal. To verify the fix, use `/proc/iomem` (it should show `Reserved`), not Memtest86+. A new Memtest86+ run is only useful for finding **new** bad blocks outside that range.
- After a kernel update, check once:
  ```bash
  cat /proc/cmdline | grep -o 'memmap=[^ ]*'
  ```
- Do **not** run `grubby --update-kernel ... --args=memmap...` again. It strips the backslash.
- If Memtest86+ finds a new bad block, add another `memmap=<SIZE>\$<START>` to every entry file and to `/etc/kernel/cmdline`.
- The address is a physical address. After a BIOS update or a RAM setting change, run Memtest86+ again to confirm the bad block has not moved.

---

## 8. Recovery if boot hangs or behaves strangely

**Option A: fix it in GRUB (one boot only). Try this first.**

1. Hold the power button to turn the laptop off, then power on.
2. At GRUB, highlight the Fedora entry and press `e`.
3. At the end of the `linux` line, make sure it reads `memmap=16K\$0x173498000`. If it is wrong, fix it or delete the whole `memmap=...` part.
4. Press `Ctrl+X`.

**Option B: restore the backed-up entries**

```bash
sudo cp -a /root/bls-entries-backup/. /boot/loader/entries/
```

**Option C: boot a live system (for example Kali or Ubuntu from the external SSD)**

Find the Fedora `/boot` partition (ext4, about 1GB; here `/dev/nvme0n1p2`) with `lsblk -f`, then:

```bash
sudo mkdir -p /mnt/fboot
sudo mount /dev/nvme0n1p2 /mnt/fboot
sudo sh -c 'grep -H "^options" /mnt/fboot/loader/entries/*.conf'
```

Edit `/mnt/fboot/loader/entries/*.conf` to correct or remove the `memmap=...` text, then:

```bash
sudo umount /mnt/fboot
sudo reboot
```

Unplug the external SSD when the screen goes dark.

---

## 9. Remove the workaround completely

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

## 10. Cleanup already done from the failed `badram` attempt

- Removed `GRUB_BADRAM` from `/etc/default/grub`.
- Removed the `badram` line from `/boot/grub2/grub.cfg` (from a live system, because the laptop could not boot) and regenerated GRUB:
  ```bash
  sudo grub2-mkconfig -o /boot/grub2/grub.cfg
  ```
- Confirmed nothing is left:
  ```bash
  sudo grep -ri badram /etc/default/grub /boot/grub2/grub.cfg /boot/efi/EFI/fedora/grub.cfg 2>/dev/null
  ```
  This prints nothing.

---

## Lessons learned

- GRUB's `badram` hangs at the ASUS logo on this firmware. Do not use it.
- `memmap` needs the backslash before `$`. Without it the kernel limits RAM to 16KB and boot fails. Recovery Option A (edit the line in GRUB with `e`) fixes this.
- `grubby` strips the backslash. Always check the entry files afterwards.
- Memtest86+ keeps reporting the block as bad even after the fix works. Verify with `/proc/iomem`.

## Notes

- This only avoids the known bad 16KB. If the RAM fails in more places over time, repeat the Memtest86+ scan.
- The fix lowers usable RAM by 16KB, which is not noticeable.
