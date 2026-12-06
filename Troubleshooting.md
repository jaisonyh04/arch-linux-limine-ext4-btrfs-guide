## Pacman database lock after snapshot restoration

After restoring a Btrfs snapshot, pacman may return:

```
error: failed to synchronize all databases (unable to lock database)
```

This occurs because `snap-pac` creates snapshots during pacman transactions, which may preserve the `/var/lib/pacman/db.lck` file.

### 1. Verify that no pacman transaction is running

```
pgrep -a -x pacman
sudo fuser -v /var/lib/pacman/db.lck
```

### 2. Remove the stale lock file

If the file exists and no package management transaction is running:

```
sudo rm /var/lib/pacman/db.lck
```

> [!IMPORTANT]
> Never remove the lock file during an active package management transaction.

### 3. Verify and update the system

```
sudo pacman -Dk
sudo pacman -Syu
```

> [!NOTE]
> This is a known behavior of `snap-pac`, not a Btrfs or Limine error.

Reference: [ArchWiki - Pacman Troubleshooting](https://wiki.archlinux.org/title/Pacman#Troubleshooting)