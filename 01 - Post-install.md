# Post-installation Automated Limine and Btrfs Snapshots

This guide picks up after you install Arch Linux with Btrfs for `/`, ext4 for `/home`, and Limine as the bootloader. 
It explains how to configure automatic Btrfs snapshots of the root filesystem.

---
## 1. Verify the filesystem layout

```bash
for mountpoint in / /boot /home /.snapshots; do
    findmnt --mountpoint "$mountpoint" -o TARGET,SOURCE,FSTYPE,OPTIONS
done

df -h /boot
```

Confirm that:

- `/` uses Btrfs with `subvol=/@`.
- `/.snapshots` uses Btrfs with `subvol=/@snapshots`.
- `/home` is a separate ext4 mount.
- `/boot` is the FAT32 EFI System Partition, shown as `vfat`, and has sufficient free space for boot files.


> [!important]
> If a mountpoint is missing or differs from this layout, check `/etc/fstab` before continuing.

---
## 2. Install Snapper, Pacman integration, and yay

### 2.1 Snapper and Pacman integration

```bash
sudo pacman -S --needed snapper snap-pac less
```

- `snapper` creates, compares, and restores Btrfs snapshots.

- `snap-pac` creates pre/post snapshots around Pacman transactions.


Verify:

```bash
pacman -Q snapper snap-pac
pacman -Ql snap-pac | grep '/usr/share/libalpm/hooks/'
```

### yay :

```bash
git clone https://aur.archlinux.org/yay.git
cd yay  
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

Edit:

```bash
sudo nano /etc/snapper/configs/root
```

Recommended starting values for an Arch desktop:

```
ALLOW_USERS=""
TIMELINE_CREATE="no"
NUMBER_CLEANUP="yes"
NUMBER_MIN_AGE="1800"
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="0"
EMPTY_PRE_POST_CLEANUP="yes"
```

> [!NOTE]
> `snap-pac` already creates pre/post snapshots for every pacman transaction. Disabling timeline snapshots avoids generating redundant snapshots while still providing recovery points for system changes.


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
yay -S limine-snapper-sync
```

---
## 6. Prepare bootable snapshots

`limine-tool` includes the btrfs snapshot overlay hooks. This installation uses traditional `mkinitcpio` hooks, so `btrfs-overlayfs` is the correct hook. 
Inspect the current configuration:

```bash
grep '^HOOKS=' /etc/mkinitcpio.conf
```

Edit:

```bash
sudo nano /etc/mkinitcpio.conf
```


Add `btrfs-overlayfs` after `filesystems`. Example:


```
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block filesystems btrfs-overlayfs fsck)
```


> [!IMPORTANT]
> Do not blindly replace your whole line. Preserve the hooks already required by your system and add only `btrfs-overlayfs` in the indicated position.

---
## 7. Apply the Limine Tool configuration


```bash
limine-update
```


> [!NOTE]
> This rebuilds initramfs images through the `mkinitcpio` integration, copies the managed kernel and initramfs artifacts to the EFI System Partition, updates the Limine EFI executable, and creates or updates the corresponding entries.


Inspect everything before rebooting:


```bash
sudo limine-list
sudo sed -n '1,240p' /boot/limine.conf
find /boot -maxdepth 4 -type f \
    \( -name 'vmlinuz*' -o -name 'initramfs*' -o -name 'BOOTX64.EFI' \) -print
df -h /boot
```


> [!NOTE]
> Confirm that `linux` and `linux-lts` are listed and their files exist. 

---
## 8. Configure limine-snapper-sync

Review and edit:

```bash
sudo nano /etc/limine-snapper-sync.conf
```

Recommended starting values for a 4 GiB ESP:

```
MAX_SNAPSHOT_ENTRIES=10
LIMIT_USAGE_PERCENT=80
ROOT_SNAPSHOTS_PATH="/@snapshots"
```


> [!NOTE]
> `ROOT_SNAPSHOTS_PATH="/@snapshots"` explicitly identifies the top-level Btrfs subvolume mounted at `/.snapshots`. 
> `MAX_SNAPSHOT_ENTRIES` limits the number of bootable snapshots shown in Limine. 
> Check available space with `df -h /boot` before raising the limit.

---
## 9. Enable automatic synchronization


```bash
sudo systemctl enable --now limine-snapper-sync.service
systemctl is-active limine-snapper-sync.service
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

Confirm that Snapper lists a new pre/post pair, `limine-snapper-list` lists a bootable snapshot, and `limine-list` shows a corresponding menu entry.

If the entry is missing, inspect the sync service log:

```bash
sudo journalctl -u limine-snapper-sync.service -b --no-pager
```


> [!NOTE]
> To verify recovery, select the snapshot from the Limine menu in a test VM. After it boots, reboot into the normal `linux` entry and verify that `/` uses `subvol=/@` and `/home` is mounted as ext4. Test the `linux-lts` entry separately.

---
## 11. Install btrfs-assistant and btrfsmaintenance


```bash
sudo pacman -S btrfs-assistant btrfsmaintenance
```

## btrfs-assistant

`btrfs-assistant` is a graphical front-end for managing btrfs filesystems. It provides an easy interface to monitor filesystem health, browse and restore Snapper snapshots, manage subvolumes, run scrub and balance operations, and configure btrfs maintenance tasks without using the command line.

## btrfsmaintenance

`btrfsmaintenance` is a collection of systemd services and timers that automates routine btrfs maintenance tasks. It periodically performs operations such as scrub (filesystem integrity verification), balance (reclaiming and redistributing allocated space), and optionally defragmentation, helping maintain filesystem health and performance over time.


Verify:


```bash
systemctl list-timers | grep btrfs
```


```bash
systemctl status btrfs-scrub.timer
systemctl status btrfs-balance.timer
```

