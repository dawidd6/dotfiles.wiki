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

### Install Nix

1. Run `sudo dnf install nix`.
1. Run `sudo systemctl enable --now nix-daemon`.

### Set up dark theme

1. Run `sudo dnf install gnome-themes-extra`.
1. Run `gsettings set org.gnome.desktop.interface gtk-theme "Adwaita-dark"`.

### Set up devcontainers

1. Run `sudo flatpak override --filesystem=/tmp com.visualstudio.code`.
1. Run `mkdir -p /home/dawidd6/.var/app/com.visualstudio.code/data/node_modules/bin`.
1. Run `ln -s /app/bin/host-spawn /home/dawidd6/.var/app/com.visualstudio.code/data/node_modules/bin/podman`.

### Set up dotfiles

1. Run `nix run nixpkgs#chezmoi -- init --apply dawidd6`.