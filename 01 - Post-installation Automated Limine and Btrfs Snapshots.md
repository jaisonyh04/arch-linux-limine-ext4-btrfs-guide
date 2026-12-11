### Purpose
Configure automated Btrfs snapshots using `snapper` and `snap-pac`.

Integrate bootable snapshots into the Limine boot menu using `limine-snapper-sync`.

This setup enables system recovery after failed package updates or configuration changes while preserving the independent `@snapshots` subvolume and separate EXT4 `/home` filesystem.

This guide continues from the [Arch Linux Installation Guide](https://github.com/jaisonyh04/arch-linux-limine-ext4-btrfs-guide) and assumes a working Arch Linux installation with Btrfs for `/`, EXT4 for `/home`, and Limine as the bootloader.

---
## 1. Verify the filesystem layout

```bash
findmnt -t btrfs,ext4,vfat
df -h /boot
```

Confirm that:

- `/` uses Btrfs with `subvol=/@`.
- `/.snapshots` uses Btrfs with `subvol=/@snapshots`.
- `/home` is a separate EXT4 filesystem.
- `/boot` is the FAT32 EFI System Partition (shown as `vfat`) and has sufficient free space for kernels, initramfs images and snapshot boot files.

---
## 2. Install Snapper, Pacman integration, and yay

### Snapper and Pacman integration

```bash
sudo pacman -S snapper snap-pac
```

- `snapper` creates, compares, and restores Btrfs snapshots.
- `snap-pac` creates pre/post snapshots around Pacman transactions.

### yay :

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
less PKGBUILD  
makepkg -si
```

---
## 3. Create Snapper's `root` configuration

The installation guide already created `@snapshots`. Snapper must create it's initial configuration, but `/.snapshots` is currently occupied by that mount. 
Reuse it as follows:

```bash
sudo umount /.snapshots
sudo rmdir /.snapshots
sudo snapper -c root create-config /
```

>The final command temporarily creates a nested `/.snapshots` subvolume.  

Verify the exact target before deleting it:

```bash
sudo btrfs subvolume show /.snapshots
```

>It must be the newly created `@/.snapshots` subvolume, not the independent `@snapshots` subvolume. Delete it and restore the mount defined in `fstab`:

```bash
sudo btrfs subvolume delete /.snapshots
sudo mkdir /.snapshots
sudo mount /.snapshots
sudo chown root:root /.snapshots
sudo chmod 0750 /.snapshots
```

Verify:

```bash
findmnt /.snapshots
sudo snapper -c root list
sudo btrfs subvolume show /.snapshots
```

>The last command must identify the independent `@snapshots` subvolume.

---
## 4. Configure the snapshot policy

```bash
sudo nano /etc/snapper/configs/root
```

Configure the following settings:

```
ALLOW_USERS=""
TIMELINE_CREATE="no"
NUMBER_CLEANUP="yes"
NUMBER_MIN_AGE="1800"
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="0"
EMPTY_PRE_POST_CLEANUP="yes"
```

Save and exit (**Ctrl** `+` **O** → **Enter** → **Ctrl** `+` **X**).

> [!NOTE]
> `snap-pac` already creates pre/post snapshots for every pacman transaction. 
> Disabling timeline snapshots avoids generating redundant snapshots while still providing recovery points for system changes.

Enable automatic cleanup:

```bash
sudo systemctl enable --now snapper-cleanup.timer
```

Verify:

```bash
systemctl status snapper-cleanup.timer
sudo snapper -c root get-config
```

---
## 5. Install limine-snapper-sync

```bash
yay -S --removemake limine-snapper-sync
```

`limine-snapper` commands:

| Command                  | Purpose                                                |
| ------------------------ | ------------------------------------------------------ |
| `limine-snapper-sync`    | Synchronizes Snapper snapshots with Limine.            |
| `limine-snapper-list`    | Lists bootable snapshots.                              |
| `limine-snapper-info`    | Displays snapshot information and verifies boot files. |
| `limine-snapper-restore` | Permanently restores a selected snapshot.              |
| `limine-snapper-remove`  | Removes snapshot boot entries from Limine.             |

---
## 6. Prepare bootable snapshots

Edit:

```bash
sudo nano /etc/mkinitcpio.conf
```

Add `btrfs-overlayfs` immediately after `filesystems` in the `HOOKS` array.

Example:

```
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block filesystems btrfs-overlayfs fsck)
```

Verify

```bash
cat /etc/mkinitcpio.conf
```

> [!important]
> Preserve your existing hooks and their order. 
> Only add `btrfs-overlayfs` after `filesystems`.

---
## 7. Apply the Limine Tool configuration

```bash
sudo limine-update
```

Inspect everything before rebooting:

```bash
sudo limine-list
cat /boot/limine.conf
```

---
## 8. Configure limine-snapper-sync

Review and edit:

```bash
sudo nano /etc/limine-snapper-sync.conf
```

Configure:

```
MAX_SNAPSHOT_ENTRIES=10
LIMIT_USAGE_PERCENT=80
ROOT_SNAPSHOTS_PATH="/@snapshots"
```

Save and exit (**Ctrl** `+` **O** → **Enter** → **Ctrl** `+` **X**).

> [!NOTE]
> `ROOT_SNAPSHOTS_PATH="/@snapshots"` explicitly identifies the top-level Btrfs subvolume mounted at `/.snapshots`. 
> `MAX_SNAPSHOT_ENTRIES` limits the number of bootable snapshots shown in Limine. 


---
## 9. Enable automatic synchronization

```bash
sudo systemctl enable --now limine-snapper-sync.service
```

---
## 10. Verify snapshot creation and boot entries

Perform a normal system update:

```bash
sudo pacman -Syu
```

```bash
sudo snapper -c root list
sudo limine-snapper-list
sudo limine-list
```

- Confirm that `snapper` lists a new pre/post pair.
- `limine-snapper-list` lists a bootable snapshot.
- `limine-list` shows a corresponding menu entry.

---
## 11. Restore a Btrfs Snapshot Using Limine

### List available snapshots

```
sudo limine-snapper-list
```

Identify and select the snapshot you want to restore based on its number, creation date and description.

### Boot into the selected snapshot

```
sudo reboot
```

From the Limine boot menu:

1. Expand the **Snapshots** menu.
2. Select the desired snapshot.
3. Boot into the snapshot.
4. Verify that the system works as expected.

> [!important]
> - Booting a snapshot from the Limine menu does not permanently restore the system. 
> - Snapshot booting allows you to inspect and test a previous system state before performing a permanent restoration.
> - Btrfs snapshots are not a replacement for independent backups.

### Permanently restore the snapshot

```bash
sudo limine-snapper-restore
```

### Reboot the system

```
sudo reboot
```

>Select the normal Arch Linux boot entry instead of a snapshot entry.

### Verify the restored system

```bash
findmnt /
uname -r
ls /usr/lib/modules
sudo pacman -Dk
systemctl --failed
```

Confirm that:

- The root filesystem is mounted from `@`.
- The running kernel has its corresponding modules.
- The Pacman database is consistent.
- No unexpected systemd services have failed.


> [!NOTE]
> Restoring a snapshot reverts system packages, configurations and files stored in the Btrfs root subvolume. 
> Personal files stored on the separate EXT4 `/home` partition are unaffected.