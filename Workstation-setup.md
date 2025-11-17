This is for Ubuntu Desktop specifically.

### Enable fingerprint authentication

1. Enroll fingerprints in settings.
1. Run `sudo pam-auth-update`.
1. Select the fingerprint checkbox.

### Disable AMD panel power savings

1. Add as root `amdgpu.abmlevel=0` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`.
1. Run `sudo update-grub`.

### Fix touchpad sometimes not working

1. Add as root `psmouse.synaptics_intertouch=0` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`.
1. Run `sudo update-grub`.

### Set auto unlock of GNOME keyring with LUKS passphrase

1. Enable user auto-login in settings.
1. Run `sudo apt install keyutils`.
1. Append `,keyscript=decrypt_keyctl` to line in `/etc/crypttab`.
1. Append ` use_authtok` to `pam_gnome_keyring.so` line in `/etc/pam.d/common-password`.
1. Run `sudo update-initramfs -u -k all`.

### Revert fonts to better ones

1. Run `sudo apt purge fonts-noto-core`.
1. Run `sudo apt install fonts-ubuntu-classic`.
1. Change fonts from `Ubuntu Sans` to `Ubuntu` in tweaks.

### Install nerd fonts

1. Go to https://www.nerdfonts.com/font-downloads
1. Download UbuntuMono fonts.
1. Run `mkdir -p ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/UbuntuMono.zip -d ~/.local/share/fonts`.
1. Run `fc-cache -fv`.

### Set up dotfiles

1. Run `nix run nixpkgs#chezmoi -- init --apply dawidd6"`.