#Install Linux on UEFI System
Check there is a internet connection by pinging google.com, if it works then continue on

##Clean the disk
gdisk /dev/sda

'x' for advanced commands

'z' to wipe the disk clean

ENTER: Yes, Yes

##Now create the partitions

cgdisk /dev/sda

###Create boot partition
[NEW]

Enter

1GiB

Setup HEX code for UEFI boot mode

EF00

Name the drive boot, make sure it is lower case
boot

###Create swap
[NEW]

Swap should be 1.5x computers RAM

6GiB

8200


Name it 

swap

##Create root partition
[NEW]

20GiB

ENTER, 8300 by default is fine

Name it 'root'

###Create home partition
[NEW]

ENTER, will fill drive with remainder of space

ENTER, 8300 by default is fine

Name it 'home'

[WRITE]

reboot computer to ensure that it was correctly written too, 'reboot'

Check using 'lsblk' and verify that they are there

##Setup drives
The boot needs to be a FAT32 

mkfs.fat -F32 /dev/sda1

Setup the swap

mkswap /dev/sda2

swapon /dev/sda2

mkfs.ext4 /dev/sda3

mkfs.ext4 /dev/sda4

##Installing Linux and Setting it up to boot
mount /dev/sda3 /mnt

mkdir /mnt/boot /mnt/home

mount /dev/sda1 /mnt/boot

mount /dev/sda4 /mnt/home

Now install Arch

pacstrap -i /mnt base base-devel



