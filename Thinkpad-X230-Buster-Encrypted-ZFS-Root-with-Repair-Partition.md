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

# Bootstrap the recovery partition

```
debootstrap buster /mnt
```

