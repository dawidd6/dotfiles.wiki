# Set up networking

	We need a second network bridge interface to give VMs IP addresses. That requires:
	- a DHCP server (`dnsmasq`)
	- packet forwarding (`sysctl`)
	- masquerading (`iptables`)

## Step by step guide

1. Edit `/etc/network/interfaces` file like this (but keep your physical interfaces and public IP address, below is just an example):

	```
	auto lo
	iface lo inet loopback

	iface eno3 inet manual

	iface eno4 inet manual

	auto vmbr0
	iface vmbr0 inet static
		address 145.239.11.206/24
		gateway 145.239.11.254
		bridge-ports eno3
		bridge-stp off
		bridge-fd 0
		hwaddress 0C:C4:7A:7A:9D:40

	iface vmbr0 inet6 static
		address 2001:41d0:203:15ce::1/128
		gateway 2001:41d0:203:15ff:ff:ff:ff:ff

	auto vmbr1
	iface vmbr1 inet static
		address 192.168.50.1
		netmask 255.255.255.0
		bridge-ports none
		bridge-stp off
		bridge-fd 0
		# NAT for VMs
		post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
		post-up   iptables -t nat -A POSTROUTING -s 192.168.50.0/24 -j SNAT --to-source 145.239.11.206
		pre-down  iptables -t nat -D POSTROUTING -s 192.168.50.0/24 -j SNAT --to-source 145.239.11.206

	source /etc/network/interfaces.d/*
	```

1. Install DHCP server package:

	```
	apt install -y dnsmasq
	```

1. Create `/etc/dnsmasq.d/vmbr1.conf` file to configure DHCP server:

	```
	# Serve DHCP only on vmbr1
	interface=vmbr1
	bind-interfaces

	# DHCP range for VMs
	dhcp-range=192.168.50.50,192.168.50.200,12h

	# Gateway = Proxmox host bridge IP
	dhcp-option=3,192.168.50.1

	# DNS servers (Google + Cloudflare)
	dhcp-option=6,1.1.1.1,8.8.8.8
	```

1. Reload network interfaces configuration:

	```
	ifreload -a
	```
