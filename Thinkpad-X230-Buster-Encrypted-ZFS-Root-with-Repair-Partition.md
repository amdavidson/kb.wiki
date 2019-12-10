Based on the [zfsonlinux guide](https://github.com/zfsonlinux/zfs/wiki/Debian-Buster-Root-on-ZFS/f51a650c6dadd0fabe1d092c29ad98bb50efbde4).

After booting from a Buster Live USB do the following...

# Prepare the installation environment

Same as [the guide](https://github.com/zfsonlinux/zfs/wiki/Debian-Buster-Root-on-ZFS/f51a650c6dadd0fabe1d092c29ad98bb50efbde4#step-1-prepare-the-install-environment)

# Partition and Prep the Disks

```
DISK=/dev/disk/by-id/ata-FIXMEWITHREALDATA
sgdisk --zap-all $DISK
cfdisk $DISK
```

Make the partition table look approximately like this:

```
Device                                                               Start       End   Sectors   Size Type
/dev/disk/by-id/ata-C400-MTFDDAK256MAM_000000001312037078CD-part1     2048      4047      2000  1000K BIOS
/dev/disk/by-id/ata-C400-MTFDDAK256MAM_000000001312037078CD-part2     4096   2101247   2097152     1G Linu
/dev/disk/by-id/ata-C400-MTFDDAK256MAM_000000001312037078CD-part3  2101248  12587007  10485760     5G Linu
/dev/disk/by-id/ata-C400-MTFDDAK256MAM_000000001312037078CD-part4 12587008 500118158 487531151 232.5G Linu
```

```
mkfs.ext4 ${DISK}-part3
mount ${DISK}-part3 /mnt
```

# Create the recovery partition

## Bootstrap the recovery partition

```
debootstrap buster /mnt
```

## Prep the recovery system

```
echo "ari-recovery" > /mnt/etc/hostname

vi /mnt/etc/hosts
# Add a line:
# 127.0.1.1       ari-recovery

ip addr show
# determine the name of the interface

vi /mnt/etc/network/interfaces.d/NAME
# auto NAME
# iface NAME inet dhcp

vi /mnt/etc/apt/sources.list
# deb http://deb.debian.org/debian buster main contrib
# deb-src http://deb.debian.org/debian buster main contrib

vi /mnt/etc/apt/sources.list.d/buster-backports.list
# deb http://deb.debian.org/debian buster-backports main contrib
# deb-src http://deb.debian.org/debian buster-backports main contrib

vi /mnt/etc/apt/preferences.d/90_zfs
# Package: libnvpair1linux libuutil1linux libzfs2linux libzfslinux-dev libzpool2linux python3-pyzfs pyzfs-doc spl spl-dkms zfs-dkms zfs-dracut zfs-initramfs zfs-test zfsutils-linux zfsutils-linux-dev zfs-zed
# Pin: release n=buster-backports
# Pin-Priority: 990
```

## Bind Mounts

```
mount --rbind /dev  /mnt/dev
mount --rbind /proc /mnt/proc
mount --rbind /sys  /mnt/sys
```

## Chroot

```
chroot /mnt /usr/bin/env DISK=$DISK bash --login
```

## Install required utilities

```
ln -s /proc/self/mounts /etc/mtab
apt update

apt install --yes locales
dpkg-reconfigure locales
dpkg-reconfigure tzdata
apt install --yes dpkg-dev linux-headers-amd64 linux-image-amd64
apt install --yes zfs-initramfs
apt install --yes cryptsetup