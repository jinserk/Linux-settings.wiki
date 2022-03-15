# Installation

Basically we can follow the procedure in [here](https://bruhtus.github.io/posts/arch-installation-guide/) except the grub installation.

# Grub install

We assume the mount status:
```
/dev/nvmen1p2  ext4  /
/dev/nvmen1p1  ESP   /boot/efi
/dev/nvmen1p3  ext4  /home
```

Remove all UEFI boot entries
```
efibootmgr -B -b xxxx
```

Install grub
```
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot/efi --boot-directory=/boot --bootloader-id=GRUB --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

Modify mkinitcpio ([Ref.](https://www.cio.com/article/238662/how-to-install-arch-linux-on-dell-xps-13-2016-in-7-steps.html))
```
vim /etc/mkinitcpio.conf
```
And add nvme in the MODULES line
```
MODULES=(nvme)
```
Now update the bootloader
```
# mkinitcpio -P
```

# Install GUI

## Gnome and GDM
Install packages
```
pacman -Syyu wayland gnome gdm networkmanager
```
Choose the `pipewire-jack` and `pipeplumber` in the following questions.

Enable network manager and gdm
```
systemctl enable NetworkManager.service
systemctl enable gdm.service
```

## Themes
```
pacman -Syu materia-gtk-theme papirus-icon-theme
```

## Gnome tweaks and shell extensions
```
pacman -Syu gnome-tweaks gnome-shell-extentions gnome-shell-extension-just-perfection-desktop
```

# Postinstallation

## Install Yay
```
sudo pacman -S base-devel git
cd /opt
sudo git clone https://aur.archlinux.org/yay.git
sudo chown -R jinserk:users yay
cd yay
makepkg -si
```

## Install Korean Fonts
Refer to [here](https://wiki.archlinux.org/title/Localization/Korean)

## Install Korean IME (KIME)
```
yay -Syu kime-bin
```

## Install Zsh and OMZ
```
yay -Syu oh-my-zsh-git pyenv direnv
```

## Install Google Chrome
```
yay -Syu google-chrome libva-intel-driver
```
Add default settings to `~/.config/chrome-flags.conf`
```
--ignore-gpu-blocklist
--enable-gpu-rasterization
--enable-zero-copy
--enable-features=VaapiVideoDecoder
```
install `xdg-desktop-portal` for pipewire support
```
yay -Syu xdg-desktop-portal-gnome xdg-desktop-portal-wlr
```
Turn on WebRTC wayland support in chrome://flags

Install codecs
```
yay -Syu libavif libheif libmpeg2 libvpx xvidcore ffmpeg
```

## Replace pulseaudio to pipewire-pulse
```
yay -Syu pipewire-pulse
```

## Install Solaar
In order to support logitech keyboard/mouse
```
yay -Syu solaar
```

## Install HP printer support
```
yay -Syu cups cups-pdf hplip hplip-plugin usbutils wget
```
run cups server
```
sudp systemctl enable cups
sudo systemctl start cups
```
Run hplip-plugin to download the proper plugin
```
/usr/bin/hp-plugin -i
```
