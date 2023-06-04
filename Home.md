# My Archlinux install notes

Whilst other people are welcome to use these notes; I created this wiki page as a guide for myself and would advise looking at my sources listed below rather than just working from this wiki.

## ISO check

Download the torrent file from https://archlinux.org/download/ and then right click the file and download the iso using Transmission.

Arco: Download either the .sha256, .md5 or .sha1
For sha256 run: sha256sum archlinux....x86_64.iso

Arch: On a system with GnuPG installed, do this by downloading the ISO PGP signature (under Checksums in the page Download) to the ISO directory, and verifying it with:

`$ gpg --keyserver-options auto-key-retrieve --verify archlinux-version-x86_64.iso.sig`

Alternatively, from an existing Arch Linux installation run:

`$ pacman-key -v archlinux-version-x86_64.iso.sig`


## Key check

Download the .sig file.

check the key: `gpg --verify arcolinux-v20.1.4.checksum.sig` (use current .sig file)

Ignore the trusted signature warning and look for "Good Signature from maintainer's name".

## Install
If you want a keymap other than en_US
```
# localectl list-keymaps | grep gb (or whatever keymap you use)
# loadkeys (enter keymap name found from the above search)

```

To identify wether your machine uses UEFI or MBR do the following:
`# ls /sys/firmware/efi/efivars` 
If it shows you the dir without errors then use UEFI

NOTE: If the disk from which you want to boot already has an EFI system partition, do not create another one, but use the existing partition instead.

### for wifi:
```
# iwctl (to enter utility - you will have a different prompt)
# device list (if you can't see after running 'ip a')
# station adapter-name (eg wlan0) scan
# station adapter-name get-networks
# station adapter-name connect network-name
# exit (back to normal prompt)
# ip a (to check you have an ip)
# ping -c 4 archlinux.org (to check you have a working connection)
```


### for mirror:
`# reflector -c Portugal -a 6 --sort rate --save /etc/pacman.d/mirrorlist`
(6 = number of hours since last updated)<br />
or Arcolinux mirrorx which is an alias for:<br />
`# reflector --age 6 --latest 20  --fastest 20 --threads 5 --sort rate --protocol https --save /etc/pacman.d/mirrorlist`

`# pacman -Sy (to refresh servers)`

### Date/time:
```
# timedatectl status (to check time is correct - use below command if not)
# timedatectl list-timezones | grep London (or your a city near you)
# timedatectl set-timezone Europe/London
# timedatectl set-ntp true
```

### Partitioning
`lsblk` (to see available storage devices)

mbr: swap + root 
uefi: efi partition + root

#### UEFI Partitioning:
cfdisk 
500M (for EFI system partition - code ef00)
Rest of disk (for / Linux filesystem)
Virtual disk are /dev/vda examples for bare metal /dev/sda or /dev/nvme

```
# mkfs.fat -F32 /dev/vda1 (efi partition name) 
# mkfs.btrfs /dev/vda2 (use -f to force if needed)
# blkid (to check the new fs)
# mount /dev/vda /mnt
# cd /mnt
# btrfs subvolume create @ (for root subvolume)
# btrfs subvolume create @home
# cd
# umount /mnt
# mount -o noatime,ssd,space_cache=v2,compress=zstd,discard=async,subvol=@ /dev/vda2 /mnt
# mkdir /mnt/home
# mount home with same options just change subvol=@home and /dev/vd2 /mnt/home
# mkdir -p /mnt/boot/efi
# mount /dev/vda1 /mnt/boot/efi
# lsblk (to check)
```

#### SWAP for UEFI

```
# dd if=/dev/zero of=/swapfile bs=1G count=2 status=progress
(gives swafile size of count)
# chmod 600 /swapfile
# mkswap /swapfile
# swapon /swapfile
# vim /etc/fstab
```
at empty space on bottom type:
/swapfile [tab] none [tab] swap [tab] defaults [tab] 0 0
then save and exit

#### MBR Partitioning:
cfdisk /dev/sda
choose dos (mbr)
Swap partition: 2x Ram swap 16G code 82 /dev/vda1
btrfs partition Linux filesystem code 83 /dev/vda2 (rest of the disk)

```
# mkswap /dev/vda1
# swapon /dev/vda1
# making the btrfs filesystem is the same as UEFI
```

### BASE Install
```
# pacstrap -K /mnt base linux linux-firmware amd-ucode (ucode for amd, intel or nvidia) btrfs-progs vim
# genfstab -U /mnt >> /mnt/etc/fstab
# cat /mnt/etc/fstab (to check)
# arch-chroot /mnt
```

### Set clock and locales
```
# ln -sf /usr/share/zoneinfo/Europe/Lisbon /etc/localtime
# hwclock --systohc
# vim /etc/locale.gen (uncomment your locale eg. gb_EN)
# locale-gen
# vim /etc/locale.conf (LANG=en_GB.UTF-8)
# vim /etc/vconsole.conf (KEYMAP=us)
```

`# vim /etc/hostname`
machine-name (anything you like)

`# vim /etc/hosts`
```
127.0.0.1      localhost
::1            localhost
127.0.1.1      machine-name.localdomain    machine-name
```

`# passwd (enter new password for root)`

=== PACMAN
```
# pacman -S grub efibootmgr(efi only) networkmanager network-manager-applet dialog wpa_supplicant reflector base-devel linux-headers bluez bluez-utils cups hplip alsa-utils pipewire pipewire-alsa pipewire-pulse pipewire-jack bash-completion openssh rsync acpi acpi_call tlp acpid   wireplumber git xdg-utils xdg-user-dirs (nvidia nvidia-utils nvidia-settings for nvidia cards) 
# pacman -S grub-btrfs
```
### Grub

#### UEFI Grub
(read MBR section for grub install under mbr)

```
# grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
# grub-mkconfig -o /boot/grub/grub.cfg
```

#### MBR Grub
```
# grub-install --target=i386-pc /dev/vda
(note for mbr we specify the disk name not the partition name)
# grub-mkconfig -o /boot/grub/grub.cfg
```

**Note**: When complete (after reboot) you can use: `$ nntui` (list wifi networks if connecting using wifi)

### Enable services
```
# systemctl enable NetworkManager
# systemctl enable blootooth (if installed)
# systemctl enable org.cups.cupsd (if installed)
# systemctl enable sshd
# systemctl enable tlp
# systemctl enable acpid
```

### Add User
```
# useradd -mG wheel username 
# passwd username
# usermod -c 'Full Name' username
# EDITOR=vim visudo (to edit sudo privelages)
uncomment: %wheel ALL=(ALL) ALL

# exit (the chroot environment to go back to root iso)
# umount -R /mnt ( to identify busy partitions and find cause with fuser
# reboot
```

`$ sudo pacman -S man (man-db)`

### Add AUR Helper
```
$ sudo pacman -S man (man-db)
$ git clone https://aur.archlinux.org/paru.git
$ cd paru
$ makepkg -si
$ cd
$ paru
$ paru -S timeshift-bin timeshift-autosnap 
$ sudo timeshift --list-devices
$ sudo timeshift --snapshot-device /dev/device-name
$ sudo timeshift --create --comments "First backup" --tags D
```

Other groups to add to your user
sys games network scanner power libvirt rfkill users video storage optical lp kvm audio

## Sources

[Arch Wiki Installation Guide](https://wiki.archlinux.org/title/Installation_guide)

[EF Linux youTube Videos](https://www.youtube.com/@eflinux)