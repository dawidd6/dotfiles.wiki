### Install system

1. Use netinst image.
1. Use expert graphical installer.
1. Use guided LVM encrypted default layout.
1. Use systemd-boot.

### Set up silent boot

1. Append `quiet splash loglevel=3 systemd.show_status=auto rd.udev.log_level=3 vt.global_cursor_default=0` to line in file `/etc/kernel/cmdline`.
1. Run `sudo update-initramfs -k all -u`.
1. Run `sudo apt install plymouth-themes`.
1. Run `sudo plymouth-set-default-theme -R bgrt`.

### Disable AMD panel power savings

1. Append `amdgpu.abmlevel=0` to line in file `/etc/kernel/cmdline`.
1. Run `sudo update-initramfs -k all -u`.

### Fix touchpad sometimes not working

1. Append `psmouse.synaptics_intertouch=0` to line in file `/etc/kernel/cmdline`.
1. Run `sudo update-initramfs -k all -u`.

### Set auto unlock of GNOME keyring with LUKS passphrase

1. Enable user auto-login in settings.
1. Run `sudo apt install keyutils`.
1. Append `,keyscript=decrypt_keyctl` to line in `/etc/crypttab`.
1. Append ` use_authtok` to `pam_gnome_keyring.so` line in `/etc/pam.d/common-password`.
1. Run `sudo update-initramfs -u -k all`.

### Enable fingerprint authentication

1. Run `sudo apt install fprintd libpam-fprintd`.
1. Enroll fingerprints in settings.
1. Run `sudo pam-auth-update`.
1. Select the fingerprint checkbox.

### Install nerd fonts

1. Go to https://www.nerdfonts.com/font-downloads
1. Download UbuntuMono and Ubuntu fonts.
1. Run `mkdir -p ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/UbuntuMono.zip -d ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/Ubuntu.zip -d ~/.local/share/fonts`.
1. Run `fc-cache -fv`.

### Set up dark theme

1. Run `sudo apt install gnome-themes-extra`.
1. Run `gsettings set org.gnome.desktop.interface gtk-theme "Adwaita-dark"`.