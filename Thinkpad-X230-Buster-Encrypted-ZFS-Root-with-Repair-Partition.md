Based on the [zfsonlinux guide](https://github.com/zfsonlinux/zfs/wiki/Debian-Buster-Root-on-ZFS/f51a650c6dadd0fabe1d092c29ad98bb50efbde4).

After booting from a [Buster Install USB](https://cdimage.debian.org/debian-cd/current/amd64/bt-dvd/) do the following...

# Create the recovery partition

## Install with Debian Installer

Using the text mode installer:

Create a partition scheme something similar to the following:
```
- 1gb ZFS /boot
- 5gb ext4 recovery
- 250gb ZFS /
```

Install a minimal system with none of the tasks selected (ssh server is optional).

Reboot into the recovery partition.

## Setup Recovery Partition

```
echo deb http://deb.debian.org/debian buster contrib >> /etc/apt/sources.list
echo deb http://deb.debian.org/debian buster-backports main contrib >> /etc/apt/sources.list
echo "Package: libnvpair1linux libuutil1linux libzfs2linux libzfslinux-dev libzpool2linux python3-pyzfs pyzfs-doc spl spl-dkms zfs-dkms zfs-dracut zfs-initramfs zfs-test zfsutils-linux zfsutils-linux-dev zfs-zed\nPin: release n=buster-backports\nPin-Priority: 990" > /etc/apt/preferences.d/90_zfs
apt update
apt install --yes dkms dpkg-dev linux-headers-$(uname -r) cryptsetup debootstrap
apt install --yes -t buster-backports zfs-dkms
```

# Format Partitions

Set a variable with the disk name: 
```
DISK=/dev/disk/by-id/scsi-SATA_disk1
```

## Create the boot pool
```
zpool create -o ashift=12 -d \
    -o feature@async_destroy=enabled \
    -o feature@bookmarks=enabled \
    -o feature@embedded_data=enabled \
    -o feature@empty_bpobj=enabled \
    -o feature@enabled_txg=enabled \
    -o feature@extensible_dataset=enabled \
    -o feature@filesystem_limits=enabled \
    -o feature@hole_birth=enabled \
    -o feature@large_blocks=enabled \
    -o feature@lz4_compress=enabled \
    -o feature@spacemap_histogram=enabled \
    -o feature@userobj_accounting=enabled \
    -o feature@zpool_checkpoint=enabled \
    -o feature@spacemap_v2=enabled \
    -o feature@project_quota=enabled \
    -o feature@resilver_defer=enabled \
    -o feature@allocation_classes=enabled \
    -O acltype=posixacl -O canmount=off -O compression=lz4 -O devices=off \
    -O normalization=formD -O relatime=on -O xattr=sa \
    -O mountpoint=/ -R /mnt bpool ${DISK}-part1
```

## Setup Luks
```
cryptsetup luksFormat -c aes-xts-plain64 -s 512 -h sha256 ${DISK}-part3
cryptsetup luksOpen ${DISK}-part3 ari-luks
```

## Setup rpool
```
zpool create -o ashift=12 \
    -O acltype=posixacl -O canmount=off -O compression=lz4 \
    -O dnodesize=auto -O normalization=formD -O relatime=on -O xattr=sa \
    -O mountpoint=/ -R /mnt rpool /dev/mapper/ari-luks
```

# Install System
Create ZFS volumes for all the data
```
zfs create -o canmount=off -o mountpoint=none rpool/ROOT
zfs create -o canmount=off -o mountpoint=none bpool/BOOT

zfs create -o canmount=noauto -o mountpoint=/ rpool/ROOT/debian
zfs mount rpool/ROOT/debian

zfs create -o canmount=noauto -o mountpoint=/boot bpool/BOOT/debian
zfs mount bpool/BOOT/debian

zfs create                                 rpool/home
zfs create -o mountpoint=/root             rpool/home/root
zfs create -o canmount=off                 rpool/var
zfs create -o canmount=off                 rpool/var/lib
zfs create                                 rpool/var/log
zfs create                                 rpool/var/spool
zfs create -o com.sun:auto-snapshot=false  rpool/var/cache
zfs create -o com.sun:auto-snapshot=false  rpool/var/tmp
zfs create                                 rpool/var/lib/AccountsService
zfs create -o com.sun:auto-snapshot=false  rpool/var/lib/docker
```

Bootstrap the base system
```
debootstrap buster /mnt
zfs set devices=off rpool
```

# Configure System

Perform normally per section 4


