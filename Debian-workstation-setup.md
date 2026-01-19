### Install using netinst.iso and expert installer

1. Use systemd-boot.

### Set up silent boot

1. Append `quiet splash loglevel=3 systemd.show_status=auto rd.udev.log_level=3 vt.global_cursor_default=0` to line in file `/etc/kernel/cmdline`.
1. Run `sudo update-initramfs -k all -u`.
1. Run `sudo apt install plymouth-themes`.
1. Run `sudo plymouth-set-default-theme -R bgrt`.