#Install Linux on UEFI System
##Clean the disk
gdisk /dev/sda

'x' for advanced commands

'z' to wipe the disk clean

ENTER: Yes, Yes

##Now recreate the partitions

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
