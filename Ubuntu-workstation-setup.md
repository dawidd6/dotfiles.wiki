### Enable fingerprint authentication

1. Enroll fingerprints in settings.
1. Run `sudo pam-auth-update`.
1. Select the fingerprint checkbox.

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

1. Run `chezmoi -- init --apply dawidd6`.