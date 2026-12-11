# Arch Linux Installation Guide

### Purpose

This guide complements the ArchWiki Installation Guide by documenting a specific setup with `Btrfs` for `/`, `ext4` for `/home`, and `Limine` as the bootloader. 

> [!IMPORTANT]
> **The ArchWiki remains the primary reference for installing Arch Linux**: [Installation guide](https://wiki.archlinux.org/title/Installation_guide)

### Why this layout?
- `Btrfs` for `/` supports automatic snapshots of the system, providing a recovery point if an update causes problems.
- `ext4` for` /home` keeps personal files on a separate, mature filesystem, so rolling back the system leaves those files untouched.
- `Limine` provides boot entries for the main and LTS kernels.
- `limine-snapper-sync` automatically adds boot entries to the Limine menu for Btrfs snapshots created by Snapper and removes those entries when the snapshots are deleted.

### Troubleshooting

For known issues and their solutions, refer to the [Troubleshooting guide](https://github.com/jaisonyh04/arch-linux-limine-ext4-btrfs-guide/blob/main/02%20-%20Troubleshooting.md).

---
## 1. Boot the live environment

> [!Important]
> This guide is intended exclusively for systems booted in UEFI mode with secure boot disabled. 
> Arch Linux installation images do not support secure boot. 
> You will need to disable secure boot to boot the installation medium. If desired, Secure Boot can be set up after completing the installation.

---
## 2. Verify the boot mode

```bash
cat /sys/firmware/efi/fw_platform_size
```

Checking Boot Mode:

- **UEFI Mode (64-bit):** If the command returns `64`, your system is booted in UEFI mode with a 64-bit x64 UEFI.

- **UEFI Mode (32-bit):** If the command returns `32`, your system is booted in UEFI mode with a 32-bit IA32 UEFI.

- **BIOS/CSM Mode:** If the command returns an error like `no such file or directory`, your system is booted in legacy BIOS mode. 


Alternatively, you can check for the existence of EFI variables by listing the directory contents with:

```bash
ls /sys/firmware/efi/efivars
```

> [!NOTE]
> If the directory exists and displays its contents, the system was booted in UEFI mode. If it does not exist, reboot and start the Arch installation medium using its UEFI entry.

---
## 3. Temporarily change the font for the Linux virtual console:


```bash
setfont ter-v24b
```

---
## 4. Verify internet


```bash
ping -c 3 archlinux.org
```


>If it works, you're ready.

> [!NOTE]
> How to connect using `iwctl `when using Wi-Fi: [iwctl](https://wiki.archlinux.org/title/Iwd#iwctl)

---
## 5. Identify the target disk where Arch Linux will be installed


```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```


For example:

```
/dev/nvme0n1
/dev/sda
/dev/vda
```


> [!important]
> Verify the disk model and capacity carefully. Selecting the wrong disk during partitioning or formatting can permanently destroy data.

---
## 6. Partition the disk

> [!important]
> This guide assumes a clean installation on a dedicated disk. 
> Partitioning and formatting can permanently destroy existing data.

Replace `<disk>` with your target disk:

```bash
cfdisk /dev/<disk>
```

Example for an **vda** drive:

```bash
cfdisk /dev/vda1
```

Create a **GPT** partition table with:

| Partition            | Size               | Type             |
| -------------------- | ------------------ | ---------------- |
| EFI System Partition | 4G                 | EFI System       |
| Root (`/`)           | 100G (recommended) | Linux filesystem |
| Home                 | Remaining space    | Linux filesystem |

<img width="1276" height="765" alt="Screenshot_20261127_163601" src="https://github.com/user-attachments/assets/3caa9cf0-314b-4c36-8a63-e8b14bd37f88" />


---
## 7. Format the partitions

Replace the placeholders with the partitions created above:

```bash
mkfs.fat -F 32 /dev/<efi-partition>
mkfs.btrfs -L Root /dev/<root-partition>
mkfs.ext4 -L Home /dev/<home-partition>
```

Example for an **vda** drive:

```bash
mkfs.fat -F 32 /dev/vda1
mkfs.btrfs -L archroot /dev/vda2
mkfs.ext4 -L archhome /dev/vda3
```
<img width="1274" height="764" alt="Screenshot_20261127_164022" src="https://github.com/user-attachments/assets/98355240-06e2-41a7-a587-e7b7c426203d" />


---
## 8. Create btrfs subvolume


```bash
mount /dev/<root-partition> /mnt

btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@snapshots

umount /mnt
```

---
## 9. Mount the filesystems


```bash
mount -o subvol=@,compress=zstd,noatime /dev/<root-partition> /mnt

mkdir -p /mnt/{boot,home,.snapshots}

mount -o subvol=@snapshots,compress=zstd,noatime /dev/<root-partition> /mnt/.snapshots
mount /dev/<home-partition> /mnt/home
mount /dev/<efi-partition> /mnt/boot
```


> [!NOTE]
> `/home` resides on a separate `ext4` partition and is not included in btrfs snapshots. 
> The `@snapshots` subvolume stores Snapper snapshots of the operating system only.


Check:


```bash
findmnt -R /mnt
findmnt /mnt/home
btrfs subvolume list /mnt
```

---
## 10. Install essential packages


```bash
pacstrap -K /mnt \
  base base-devel git \
  linux linux-headers \
  linux-lts linux-lts-headers \
  linux-firmware zram-generator vim nano sudo \
  limine btrfs-progs efibootmgr less
```


> [!important]
> **CPU microcode**: During `pacstrap`, add `intel-ucode` for an Intel processor or `amd-ucode` for an AMD processor. Install only the package that matches your CPU.

---
## 11. Fstab


```bash
genfstab -U /mnt >> /mnt/etc/fstab
```


> [!NOTE]
> This generates an `fstab` file with **persistent block device naming** using `genfstab`.


Check:


```bash
cat /mnt/etc/fstab
```

---
## 12. Chroot


```bash
arch-chroot /mnt
```


>At this point, you've successfully installed the base system onto the disk. The next steps are configuring the installed system so it can boot on its own.

---
## 13. zram-generator


```bash
nano /etc/systemd/zram-generator.conf
```



```
[zram0] 
zram-size = ram / 2 
compression-algorithm = zstd 
swap-priority = 100
```


Save and exit (**Ctrl** `+` **O** → **Enter** → **Ctrl** `+` **X**).

---
## 14. Time

### 14.1 Find your time zone:

List the available regions, then list the cities in your region. 
For example:

```bash
ls /usr/share/zoneinfo
ls /usr/share/zoneinfo/America
```

### 14.2 Set the time zone by replacing `<Region>/<City>` with your correct time zone:


```bash
ln -sf /usr/share/zoneinfo/<Region>/<City> /etc/localtime
```


### 14.3 Generate `/etc/adjtime`:


```bash
hwclock --systohc
```


Verify:


```bash
date
```

---
## 15. Localization

Open the file:


```bash
nano /etc/locale.gen
```


Find the locales you want and uncomment them by removing the #.

For an English system, uncomment:


```
en_US.UTF-8 UTF-8
```


Save and exit (Ctrl + O, Enter, Ctrl + X).

### 15.1 Generate the locales


```bash
locale-gen
```


You should see output similar to:


```
Generating locales...

  en_US.UTF-8... done

  Generation complete.
```


### 15.2 Set the default locale

If you want your system in English, run:


```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```


You can check the file with:


```bash
cat /etc/locale.conf
```


Expected output:


```
LANG=en_US.UTF-8
```

---
## 16. Network configuration


### 16.1 Set the system hostname by creating the `/etc/hostname` file:


```bash
echo "<hostname>" > /etc/hostname
```


Replace `<hostname>` with the desired hostname.


Example:


```bash
echo "archlinux" > /etc/hostname
```


Verify:


```bash
cat /etc/hostname
```


### 16.2 Configure /etc/hosts


```bash
nano /etc/hosts
```


Add the following:


```
127.0.0.1   localhost

::1         localhost

127.0.1.1   <hostname>.localdomain <hostname>
```


Save and exit (Ctrl + O, Enter, Ctrl + X).

Display the file:


```bash
cat /etc/hosts
```


Expected output:


```
127.0.0.1   localhost

::1         localhost

127.0.1.1   archlinux.localdomain archlinux
```

---
## 17. Root password


```bash
passwd
```


> [!NOTE]
> You'll be prompted to enter and confirm a password. As you type, **nothing will appear on the screen**, this is normal in Linux.

---
## 18. Users and groups

Replace `<username>` with the desired username:


```bash
useradd -m -G wheel -s /bin/bash <username>
```


> [!NOTE]
> What the options mean:
> 
> `-m` = Create a home directory (/home/username)
> 
> `-G wheel` = Add the user to the wheel group (needed for sudo)
>   
> `-s /bin/bash` = Set Bash as the default shell

### 18.1 Set your user's password


```bash
passwd <username>
```


Again, enter and confirm the password.

### 18.2 Allow the wheel group to use sudo

Open the sudoers file **using** **visudo** (never edit it directly with nano):


```bash
EDITOR=nano visudo
```


Find this line:


```
#%wheel ALL=(ALL:ALL) ALL
```


Remove the # so it becomes:


```
%wheel ALL=(ALL:ALL) ALL
```


Save and exit (Ctrl + O, Enter, Ctrl + X).


> [!NOTE]
> visudo checks the file for syntax errors before saving, which helps prevent accidentally breaking sudo.


Verify:

```bash
id <username>
```


>You should see that **username** belongs to the wheel group.

---
## 19. Boot loader

Switch to your newly created user account:


```bash
su - <username>
```



```bash
sudo pacman -S --needed git base-devel rust
```


### 19.1 Install limine-tool


```bash
git clone https://github.com/CatOS-dev/limine-tool.git
cd limine-tool/packaging/arch
less PKGBUILD
makepkg -si
```



Verify:


```bash
pacman -Q limine-tool
```



```bash
command -v limine-install
command -v limine-mkinitcpio
command -v limine-entry-tool
```



> [!NOTE]
> You should get paths under `/usr/bin/`. The package provides these commands through a single `/usr/lib/limine/limine-tool` multicall executable.


Return to root:


```bash
exit
```


### 19.2 Verify ESP detection


```bash
bootctl --print-esp-path
```


Expected:


```
/boot
```


### 19.3 Configure Limine

First obtain the **PARTUUID** of the **btrfs root partition**:


```bash
blkid -s PARTUUID -o value /dev/<root-partition>
```


```bash
lsblk -o NAME,FSTYPE,PARTUUID,MOUNTPOINTS
```
<img width="685" height="50" alt="Screenshot_20261127_171306" src="https://github.com/user-attachments/assets/e287eff5-2820-40ea-9f40-61d8405e9910" />


Then create:


```bash
nano /etc/default/limine
```


with:


```bash
ESP_PATH=/boot
KERNEL_CMDLINE[default]=root=PARTUUID=YOUR_PARTUUID rootflags=subvol=@ rw rootfstype=btrfs quiet
KERNEL_CMDLINE[linux-lts]=root=PARTUUID=YOUR_PARTUUID rootflags=subvol=@ rw rootfstype=btrfs
FIND_BOOTLOADERS=no
```


> [!important]
> Replace `YOUR_PARTUUID` with the `PARTUUID` from blkid.

<img width="1275" height="764" alt="Screenshot_20261127_171329" src="https://github.com/user-attachments/assets/f24a60b1-70d6-4ae7-9e0b-27caa6b98043" />


Save and exit (Ctrl + O, Enter, Ctrl + X).

### 19.4 Install Limine into the EFI System Partition


```bash
limine-install
```


> [!NOTE]
> `limine-install` reads its configuration from `/etc/default/limine`. In this guide, `ESP_PATH=/boot` is configured beforehand so the correct EFI System Partition is used. If `ESP_PATH` is omitted, `limine-install` will attempt to detect the ESP automatically.


### 19.5 Generate the initial configuration and kernel entries:


```bash
limine-update
```


Verify:

```bash
limine-list 
cat /boot/limine.conf 
efibootmgr --verbose
```


> [!NOTE]
> The tool automatically creates entries for both `linux` and `linux-lts` using your current `mkinitcpio` presets. Future kernel updates regenerate the entries automatically.

---
### 19.6 [OPTIONAL] Configure Limine boot menu

```bash
nano /boot/limine.conf
```

Remove the existing `default_entry:` line and add the following global options:

```
remember_last_entry: yes
interface_resolution: 1920x1080
```

Place them **before the first boot entry**.

Save and exit (Ctrl + O, Enter, Ctrl + X).

Verify:

```bash
cat /boot/limine.conf
```

Example output:

```
### Read more at config document: https://github.com/Limine-Bootloader/Limine/blob/v12.x/CONFIG.md  
### Auto-generated by limine-tool  
  
### Show warning instead of panic on hash mismatch  
hash_mismatch_panic: no  
  
timeout: 3  
remember_last_entry: yes  
interface_resolution: 1920x1080  
wallpaper: boot():/limine.png  
  
  
/+Arch Linux  
### This OS entry is auto-generated by limine-entry-tool  
comment: Arch Linux  
comment: machine-id=0e6f4bbc4abe4bdca6fe8232f5d72007 order-priority=50    
 //linux  
 ### This kernel entry is auto-generated by limine-entry-tool  
 comment: Kernel version: 7.3.8-arch1-1  
 comment: kernel-id=linux  
 protocol: linux  
 module_path: boot():/0e6f4bbc4abe4bdca6fe8232f5d72007/linux/initramfs#a491dcc9ba4e2e0faab1771d481898b304429685c70d870e28b775e80024f867d4621b2075339a14da9478aa428082c7730c9  
528b52cad7d852f5cac8131dfe4  
 path: boot():/0e6f4bbc4abe4bdca6fe8232f5d72007/linux/vmlinuz#f4161b9b35cae43e0f5f4152c04b98a7b109e731966c5b931a8d5c0afba98018c1eae5850d3610c874683d9158b243e67f0150d2ea313a  
2d875eb86a57e30105  
 cmdline: root=PARTUUID=cb93b7a9-3523-48dc-a6d3-91475c315044 rootflags=subvol=@ rw rootfstype=btrfs quiet
  
/+Windows  
### This EFI entry is auto-generated by limine-entry-tool  
//Windows 11 Pro  
comment: Boot into Windows 11 Pro  
comment: order-priority=20    
protocol: efi  
path: uuid(ba060629-7389-49c0-a269-1b8d656a4aa7):/EFI/Microsoft/Boot/bootmgfw.efi
```

#### Explanation

|Option|Function|
|---|---|
|`remember_last_entry: yes`|Remembers the last booted operating system using UEFI variables.|
|`interface_resolution: 1920x1080`|Sets the Limine interface resolution to Full HD.|

---
## 20. General Desktop & Utilities

### 20.1 Functional Plasma desktop


```bash
pacman -S plasma-desktop plasma-login-manager plasma-pa \
    pipewire-alsa kscreen breeze-gtk kde-gtk-config kwallet-pam \
    fastfetch power-profiles-daemon
```

### 20.2 Networking & firewall


```bash
pacman -S networkmanager plasma-nm firewalld plasma-firewall 
```

### 20.3 Applications


```bash
pacman -S konsole dolphin ark kate gwenview
pacman -S firefox btop vlc kcalc okular
pacman -S spectacle kinfocenter
```

### 20.4 Enable the required system services


```bash
systemctl enable NetworkManager.service firewalld.service plasmalogin.service power-profiles-daemon.service
```


>If you use Bluetooth, add:

```bash
pacman -S bluez bluez-utils bluedevil
systemctl enable bluetooth.service
```

---
## 21. Graphics driver

Run the command that matches your hardware before rebooting.

### 21.1 NVIDIA


```bash
pacman -S nvidia-open-dkms nvidia-utils 
```

> [!NOTE]
> For supported Turing and newer GPUs, install the open NVIDIA kernel modules. 
> The DKMS package builds modules for both `linux` and `linux-lts` using the headers installed earlier.

> [!IMPORTANT]
> For older GPUs, identify your model and select the matching package from the [ArchWiki NVIDIA page](https://wiki.archlinux.org/title/NVIDIA).

### 21.2 INTEL


```bash
sudo pacman -S mesa vulkan-intel
```


### 21.3 AMD


```bash
sudo pacman -S mesa vulkan-radeon
```


### 21.4 Virtual Machine


```bash
sudo pacman -S mesa mesa-utils
```


---
## 22. Exit the chroot environment and reboot


```bash
exit
```



```bash
umount -R /mnt
```



```bash
reboot
```
<img width="1275" height="764" alt="Screenshot_20261127_172159" src="https://github.com/user-attachments/assets/2a18b603-1065-4404-b0e3-d76e637c1806" />
<img width="1275" height="764" alt="Screenshot_20261127_172211" src="https://github.com/user-attachments/assets/c0ffe82a-54fc-4317-8d22-5803892a11f3" />
<img width="1276" height="765" alt="Screenshot_20261127_172411" src="https://github.com/user-attachments/assets/b1bf8647-6490-4c09-a50a-1ea8dd47febf" />
<img width="1276" height="766" alt="Screenshot_20261127_174343" src="https://github.com/user-attachments/assets/dca1007a-0994-430e-a27e-ac3db333feb5" />



> [!important]
> **Next step**
> After booting into the installed system, follow the [post-installation guide](https://github.com/jaisonyh04/arch-linux-limine-ext4-btrfs-guide/blob/main/01%20-%20Post-installation%20Automated%20Limine%20and%20Btrfs%20Snapshots.md) to set up automatic Btrfs snapshots and add bootable snapshots to the Limine menu.

