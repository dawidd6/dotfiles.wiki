### Disable AMD panel power savings

1. Run `sudo grubby --update-kernel=ALL --args=amdgpu.abmlevel=0`.

### Fix touchpad sometimes not working

1. Run `sudo grubby --update-kernel=ALL --args=psmouse.synaptics_intertouch=0`.

### Install nerd fonts

1. Go to https://www.nerdfonts.com/font-downloads
1. Download UbuntuMono and Ubuntu fonts.
1. Run `mkdir -p ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/UbuntuMono.zip -d ~/.local/share/fonts`.
1. Run `unzip -o ~/Downloads/Ubuntu.zip -d ~/.local/share/fonts`.
1. Run `fc-cache -fv`.

### Set up dotfiles

1. Run `nix run nixpkgs#chezmoi -- init --apply dawidd6"`.