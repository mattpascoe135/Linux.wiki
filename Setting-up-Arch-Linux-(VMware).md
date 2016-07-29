# Arch Linux Gnome
## Installation Steps (VMware Setup)
This is my Arch Linux installation guide based off of the wiki available at: https://wiki.archlinux.org/index.php/beginners'_guide.

**Note: 
This install guide is for "archlinux-2016.07.01-dual.iso" file

_fdisk -l_

### Setup the partition table for Arch

_cfdisk /dev/sda_

Select _"dos"_

**[New] -> 1G -> [Primary] -> [Bootable]**

**[New] -> 2G -> [Primary] -> [Type] -> Linux swap / Solaris**

**[New] -> default -> [Primary]**

**[Write]**

**[Quit]**

###After setting it up check that the partition table is correct.

_fdisk -l_

_mkfs.ext4 /dev/sda1_

_mkswap /dev/sda2_

_swapon /dev/sda2_

_mkfs.ext4 /dev/sda3_

###Mount the paritions

_mount /dev/sda3 /mnt_

_mkdir /mnt/boot /mnt/var /mnt/home_

_mount /dev/sda1 /mnt/boot_

###Setup core system

_pacstrap /mnt base base-devel_

_pacman -Syu_

_pacstrap /mnt grub-bios_

_genfstab -p /mnt >> /mnt/etc/fstab_

_arch-chroot /mnt_

*hwclock --systohc --utc*

*mkinitcpio -p linux*

*passwd root*
_enter password_

*useradd -m -g users -G wheel -s /bin/bash matt*

*passwd matt*
_enter password_

*grub-install /dev/sda*

*grub-mkconfig -o /boot/grub/grub.cfg*

*exit*

*exit*

_reboot_

###Setup Internet Connection
The system will reboot

_root_

_hostnamectl set-hostname archlinux_

_systemctl enable dhcpcd_

_systemctl start dhcpcd_

Check the IP address is working using:
_ip addr_

And: _ping www.google.com_

###Add account to the sudo account

_nano /etc/sudoers_

Under _root ALL=(ALL) ALL_ add _matt ALL=(ALL) ALL_

Save and exit nano

###install Gnome DME

_pacman -S xorg_

"Enter", "Enter"

And install the packages

_pacman -S xterm xorg-xclock xorg-twm xorg-xinit xorg-server-utils_

_pacman -Syy gnome gnome-extra gnome-tweak-tool_

"enter", "enter"

systemctl enable gdm

###Setup locale

nano /etc/locale.gen

Uncomment "en_US.UTF-8 UTF-8" and "en_US ISO-8859-1"; afterwards save and exit.

_locale-gen_

###Setup Gnome to boot by default

_nano /etc/gdm/custom.conf_

Uncomment "WaylandEnable=false", then save and exit.

_reboot_

VM should now boot into login GUI, login with username and open up terminal

_localectl set-locale LANG="en_US.UTF-8"_

_reboot_

###Check the IP address is still working using terminal:
_ip addr_

And: _ping www.google.com_

###setup VMWare tools
_sudo pacman -Syy net-tools gtkmm_

_sudo pacman -Syy open-vm-tools_

_reboot_

And the base installation should be complete, to see additional changes that can be made.




