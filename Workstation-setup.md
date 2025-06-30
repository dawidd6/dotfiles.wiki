This is for Ubuntu Desktop specifically.

### Enable fingerprint authentication

1. Enroll fingerprints in settings.
1. Run `sudo pam-auth-update`.
1. Select the fingerprint checkbox.

### Disable AMD panel power savings

1. Add as root `amdgpu.abmlevel=0` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`.
1. Run `sudo update-grub`.

### Set auto unlock of GNOME keyring with LUKS passphrase

1. Enable user auto-login in settings.
1. Run `sudo apt install keyutils`.
1. Append `,keyscript=decrypt_keyctl` to line in `/etc/crypttab`.
1. Append ` use_authtok` to `pam_gnome_keyring.so` line in `/etc/pam.d/common-password`.
1. Run `sudo update-initramfs -u -k all`.

### Replace snap with flatpak

1. Run `sudo apt purge snapd`.
1. Run `sudo apt-mark hold snapd`.
1. Run `rm -rf ~/snap`.
1. Go to https://flathub.org/setup/Ubuntu (don't install gnome-software).
1. Follow instructions there.

### Revert fonts to better ones

1. Run `sudo apt install fonts-ubuntu-classic`.
1. Run `sudo apt purge fonts-noto-core`.
1. Run `sudo apt-mark hold fonts-ubuntu fonts-noto-core`.

### Install nerd fonts

1. Go to https://www.nerdfonts.com/font-downloads
1. Download UbuntuMono fonts.
1. Run `mkdir -p ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/UbuntuMono.zip -d ~/.local/share/fonts`.
1. Run `fc-cache -fv`.

### Install uidmap for podman

1. Run `sudo apt install uidmap`.

### Install virt-manager

1. Run `sudo apt install virt-manager virtiofsd`.
1. Run `sudo usermod -aG kvm,libvirt $USER`.

### Install Brave

1. Go to https://brave.com/linux.
1. Follow instructions there.

### Install 1Password

1. Go to https://1password.com/downloads/linux.
1. Follow instructions there.
1. Run `sudo apt update`.
1. Run `sudo apt install 1password-cli`.
1. Add 1Password to the autostart list, including `--silent` flag in Exec field.

### Install VSCode

1. Go to https://code.visualstudio.com/download.
1. Follow instructions there.

### Install incus

1. Go to https://github.com/zabbly/incus.
1. Follow instructions there.
1. Run `sudo adduser $USER incus-admin`.

### Install flox (Nix)

1. Go to https://flox.dev.
1. Follow instructions there.

### Install MEGA

1. Go to https://mega.io/desktop.
1. Follow instructions there.

### Set up dotfiles

1. Run `git clone https://github.com/dawidd6/dotfiles ~/.dotfiles`.
1. Run `cd ~/.dotfiles`.
1. Run `nix-shell -p stow --run "stow common personal/work"`.

### Set up desktop

1. Open SaveDesktop app.
1. Import `desktop.sd.tar.gz` file from MEGA drive.
1. Log out and log back in.
