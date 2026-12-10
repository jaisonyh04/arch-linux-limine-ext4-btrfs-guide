### Purpose

- Configure persistent filesystem mounts on Arch Linux using `/etc/fstab`, ensuring that additional internal SSDs and HDDs are automatically mounted at boot without requiring manual intervention.
- Use filesystem UUIDs instead of device names such as `/dev/sdb1`, since device names may change between boots or hardware configurations.

---
## 1. Identify and partition the target drives

```
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

Open `cfdisk` for each drive:

```
sudo cfdisk /dev/sda
sudo cfdisk /dev/nvme0n1
```

For each drive:

1. Select `gpt` if prompted to choose a partition table.
2. Select **Free space** → **New**.
3. Allocate the desired partition size.
4. Set the partition type to **Linux filesystem**.
5. Select **Write** and type `yes` to confirm.
6. Select **Quit**.

---
## 2. Format the partitions

```
sudo mkfs.ext4 -L Data /dev/sda1
sudo mkfs.ext4 -L Games /dev/nvme0n1p1
```

- `mkfs.ext4`: Creates an EXT4 filesystem.
- `-L`: Assigns a filesystem label.
- `Data` and `Games`: Filesystem labels.
- `/dev/sda1` and `/dev/nvme0n1p1`: Target partitions.

---
## 3. Create the Mount Points

Create dedicated directories under `/mnt`:

```
sudo mkdir -p /mnt/data
sudo mkdir -p /mnt/games
sudo mkdir -p /mnt/backup
```

Adjust the directory names according to the purpose of each drive.

Example directory structure:

```
/mnt/
├── data/
├── games/
└── backup/
```

---
## 4. Verify the target partitions

```
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

Identify the partitions you want to mount and record their:

- Filesystem UUID.
- Filesystem type (`ext4`, `btrfs`, `ntfs`, etc.).
- Intended mount point.

---
## 5. Configure `/etc/fstab`

Open the filesystem table:

```
sudo nano /etc/fstab
```

Each entry contains six fields:

```
<device> <mountpoint> <filesystem> <options> <dump> <fsck>
```

|Field|Description|
|---|---|
|`device`|Filesystem UUID or device identifier.|
|`mountpoint`|Directory where the filesystem is mounted.|
|`filesystem`|Filesystem type.|
|`options`|Mount behavior and permissions.|
|`dump`|Legacy backup flag, normally `0`.|
|`fsck`|Filesystem check order at boot.|
### EXT4 drives

```
# Data drive
UUID=<UUID> /mnt/data ext4 defaults,nofail 0 2

# Games drive
UUID=<UUID> /mnt/games ext4 defaults,nofail 0 2
```

### Btrfs drives

```
# Data drive
UUID=<UUID> /mnt/backup btrfs defaults,nofail 0 0
```

### NTFS drives (Windows-compatible)

First, identify your user's UID and GID:

```
id
```

Add the corresponding entry:

```
# Windows shared drive / Backup drive
UUID=<UUID> /mnt/data ntfs3 defaults,nofail,uid=1000,gid=1000,umask=022,windows_names 0 0
```

> [!NOTE]
> - Replace `<UUID>` with the actual filesystem UUID and adjust the UID and GID accordingly.

### Mount options explained

|Option|Purpose|
|---|---|
|`defaults`|Standard filesystem mount behavior.|
|`nofail`|Allows boot to continue if the drive is unavailable.|
|`uid=1000`|Assigns user ownership for NTFS.|
|`gid=1000`|Assigns group ownership for NTFS.|
|`umask=022`|Restricts write permissions for other users.|
|`windows_names`|Prevents filenames incompatible with Windows.|
|`0 2`|Enables boot-time filesystem checks for secondary EXT4 partitions.|
|`0 0`|Disables boot-time filesystem checks through `fstab`.|

---
## 6. Validate and Apply the Configuration

1. Reload the systemd configuration:

```
sudo systemctl daemon-reload
```

2. Validate `/etc/fstab` before mounting:

```
sudo findmnt --verify --verbose
```

Expected output

```
Success, no errors or warnings detected
```

3. Mount all eligible filesystems defined in `/etc/fstab`:

```
sudo mount -av
```

- `-a`: Mounts filesystems configured in `/etc/fstab`, except those excluded with `noauto`.
- `-v`: Displays verbose output.

4. Resolve any configuration errors before rebooting.

---
## 7. Configure Filesystem Ownership

For personal EXT4 or Btrfs drives, inspect the existing ownership after mounting:

```
ls -ld /mnt/data /mnt/games /mnt/backup
```

If necessary, assign ownership of the mounted filesystem's root directory to your current user:

```
sudo chown "$USER:$(id -gn)" /mnt/data
sudo chown "$USER:$(id -gn)" /mnt/games
sudo chown "$USER:$(id -gn)" /mnt/backup
```

> [!important]
> - Only run these commands against successfully mounted **Linux filesystems** that you intend to own.
> - For **NTFS**, ownership is configured through the `uid` and `gid` mount options instead.

---
## 8. Verify the Mounted Filesystems

```
lsblk -f
```

```
df -hT
```

Verify individual mount points:

```
findmnt --mountpoint /mnt/data
findmnt --mountpoint /mnt/games
findmnt --mountpoint /mnt/backup
```

Test write permissions as a regular user:

```
touch /mnt/data/.mount-test
rm /mnt/data/.mount-test
```

Repeat for the other writable drives as necessary.

---
## 9. Verify Persistent Mounting After Reboot

```
sudo reboot
```

After logging in:

```
lsblk -f
df -hT
systemctl --failed
```

Confirm that all configured drives are mounted at their expected locations.

<img width="1261" height="580" alt="image" src="https://github.com/user-attachments/assets/0cb578e6-1351-43a1-b474-082878079a55" />
<img width="1315" height="284" alt="image" src="https://github.com/user-attachments/assets/17be5664-3cc8-40b5-bf37-952324c2f62f" />
<img width="1315" height="400" alt="image" src="https://github.com/user-attachments/assets/1d28fa21-e66b-46f6-ace7-2e4e7c4b11e8" />

