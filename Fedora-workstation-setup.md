### Disable AMD panel power savings

1. Run `sudo grubby --update-kernel=ALL --args=amdgpu.abmlevel=0`.

### Fix touchpad sometimes not working

1. Run `sudo grubby --update-kernel=ALL --args=psmouse.synaptics_intertouch=0`.

### Install Nix

1. Run `sudo dnf install nix`.
1. Run `sudo systemctl enable --now nix-daemon`.

### Set up dark theme

1. Run `sudo dnf install gnome-themes-extra`.
1. Run `gsettings set org.gnome.desktop.interface gtk-theme "Adwaita-dark"`.

### Set up gdm

1. Run `sudo cp ~/.config/monitors.xml /etc/xdg/`.
1. Run `sudo restorecon /etc/xdg/monitors.xml`.

### Set up devcontainers

1. Run `sudo flatpak override --filesystem=/tmp com.visualstudio.code`.
1. Run `mkdir -p ~/.var/app/com.visualstudio.code/data/node_modules/bin`.
1. Run `ln -s /app/bin/host-spawn ~/.var/app/com.visualstudio.code/data/node_modules/bin/podman`.

### Set up dotfiles

1. Run `nix run nixpkgs#chezmoi -- init --apply dawidd6`.