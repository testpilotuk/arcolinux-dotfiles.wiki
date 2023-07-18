# My Archlinux install notes

Whilst other people are welcome to use these notes; I created this wiki page as a guide for myself and would advise looking at my sources listed below rather than just working from this wiki.

## ISO check

Download the torrent file from https://archlinux.org/download/ and then right click the file and download the iso using Transmission.

Arco: Download either the .sha256, .md5 or .sha1
For sha256 run: sha256sum archlinux....x86_64.iso

Arch: On a system with GnuPG installed, do this by downloading the ISO PGP signature (under Checksums on the Download page) to the ISO directory, and verifying it with:

`$ gpg --keyserver-options auto-key-retrieve --verify archlinux-version-x86_64.iso.sig`

Alternatively, from an existing Arch Linux installation run:

`$ pacman-key -v archlinux-version-x86_64.iso.sig`


## Key check

Download the .sig file.

check the key: `gpg --verify arcolinux-v20.1.4.checksum.sig` (use current .sig file)

Ignore the trusted signature warning and look for "Good Signature from maintainer's name".

## Install
If you want a keymap other than US
```
# localectl list-keymaps | grep uk (or whatever keymap you use)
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
`# reflector -c Portugal -a 6 --sort rate --save /etc/pacman.d/mirrorlist`<br/>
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
`lsblk` (to see available storage devices)<br />

mbr: swap (if needed) + root<br />
uefi: efi partition + root<br />

#### UEFI Partitioning:
cfdisk<br />
500M (for EFI system partition - code ef00)<br />
Rest of disk (for / Linux filesystem)<br />
Virtual disk are /dev/vda examples for bare metal /dev/sda or /dev/nvme<br />

```
# mkfs.fat -F32 /dev/sda1 (efi partition name) 
# mkfs.btrfs /dev/sda2 (use -f to force if needed)
# blkid (to check the new fs)
# mount /dev/sda2 /mnt
# cd /mnt
# btrfs subvolume create @ (for root subvolume)
# btrfs subvolume create @home

```
**Note**: If you want a swapfile create a new subvolume for this and read the [Archwiki btrfs entry](https://wiki.archlinux.org/title/btrfs). Also add any other subvolumes you would like such as @log on /var/log and @tmp on /tmp.

```
# cd
# umount /mnt
# mount -o rw,noatime,ssd,space_cache=v2,compress=zstd,discard=async,subvol=@ /dev/sda2 /mnt
# mkdir /mnt/home
# mount home with same options just change subvol=@home and /dev/vd2 /mnt/home
# mkdir -p /mnt/boot/efi 
# mount /dev/sda1 /mnt/boot/efi
# lsblk (to check)
```

#### MBR Partitioning:
cfdisk /dev/sda<br />
choose dos (mbr)<br />
Swap partition: 2x Ram swap 16G code 82 /dev/sda1<br />
btrfs partition Linux filesystem code 83 /dev/sda2 (rest of the disk)

```
# mkswap /dev/sda1
# swapon /dev/sda1
```
**Note**: making the btrfs filesystem is the same as UEFI


### BASE Install
```
# pacstrap -K /mnt base base-devel linux linux-firmware amd-ucode (ucode for amd, intel or nvidia) btrfs-progs vim
# genfstab -U /mnt >> /mnt/etc/fstab
# cat /mnt/etc/fstab (to check)
# arch-chroot /mnt
```

### Set clock and locales
```
# ln -sf /usr/share/zoneinfo/Europe/Lisbon /etc/localtime
# hwclock --systohc
# vim /etc/locale.gen (uncomment your locale eg. en_GB.UTF8)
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

### PACMAN
```
# pacman -S grub efibootmgr(efi only) networkmanager network-manager-applet dialog  reflector linux-headers bluez bluez-utils cups hplip alsa-utils pipewire pipewire-alsa pipewire-pulse pipewire-jack bash-completion rsync wireplumber git xdg-utils xdg-user-dirs (nvidia nvidia-utils nvidia-settings for nvidia cards) grub-btrfs

(On laptop also install wpa_supplicant acpi acpi_call tlp acpid)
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
# grub-install --target=i386-pc /dev/sda
(note for mbr we specify the disk name not the partition name)
# grub-mkconfig -o /boot/grub/grub.cfg
```

**Note**: When complete (after reboot) you can use: `$ nmtui` to list wifi networks

### Enable services
```
# systemctl enable NetworkManager
# systemctl enable bluetooth
# systemctl enable cups.service
# systemctl enable tlp (if installed)
# systemctl enable acpid (if installed)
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
On reboot login as the new user and create new home dirs<br />
`$ xdg-usr-dirs-update`

We will need man pages:<br />
`$ sudo pacman -S man (choose man-db)`

### Add AUR Helper
```
$ git clone https://aur.archlinux.org/paru.git (paru or yay or both)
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

`usermod -a -G 1stgroup,2ndgroup,3rdgroup username`

## Essential software

```
$ sudo pacman -S xorg-server xorg-xinit xorg-xsetroot xorg-apps curl wget alacritty font-manager system-config-printer thunar thunar-archive-plugin thunar-media-tags-plugin thunar-volman gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp gvfs-nfs gvfs-smb pavucontrol leafpad tree ttf-jetbrains-mono-nerd
```

## Install some favourites

```
$ sudo pacman -S btop exa starship tldr neofetch imagemagick feh gimp inkscape libreoffice xwallpaper firefox discord lollypop gst-plugins-bad gst-plugins-base gst-plugins-good gst-plugins-ugly thunderbird skypeforlinux-stable-bin steam neovim

```

`$ paru joplin-desktop arcolinux-meta-steam-amd`

### For my focusrite scarlett 2i2 3rd gen
$ sudo su<br />
$ echo "options snd_usb_audio vid=0x1235 pid=0x8210 device_setup=1" > /etc/modprobe.d/snd_usb_audio.conf

## Sources

[Arch Wiki Installation Guide](https://wiki.archlinux.org/title/Installation_guide)<br />
[EF Linux youTube Videos](https://www.youtube.com/@eflinux)<br />
[Unfa's Focusrite Scarlett setup](https://www.youtube.com/watch?v=5zFA5piXf8Q&t=540s)