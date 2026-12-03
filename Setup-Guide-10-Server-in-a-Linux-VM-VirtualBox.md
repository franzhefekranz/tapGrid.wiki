## 10. Server in a Linux VM (VirtualBox)

The server part needs no Pi hardware and runs just the same in a Linux VM, e.g. on an existing Windows or Linux computer with VirtualBox. The terminals remain Raspberry Pis. In the VM, the DS3231, display and card reader are omitted; it cannot be a terminal itself.

1. **Create the VM**: Debian 12 or 13 (64-bit) as ISO from debian.org, 1 CPU, 1–2 GB RAM, 16 GB disk. During installation select only “SSH server” and “standard system utilities”, create the user `pi` (otherwise adapt the paths in the service files).
2. **Network**: in VirtualBox choose **Settings → Network → Attached to: Bridged Adapter**. With the default setting “NAT” the terminals cannot reach the VM. Assign a fixed address for the VM in the router.
3. **Time**: install the VirtualBox Guest Additions or use chrony only. The VM gets the time from the internet and passes it on to the terminals via chrony (`chrony-server.conf` as in 4.6, without the DS3231 part). Without internet the VM's clock continues with the clock of the host.
4. **Software**: sections 5.1 `(packages “Server”)`, 5.2–5.5, 5.7 and 7.1, 7.5 as on the Pi. Set the hostname in the VM with `sudo hostnamectl set-hostname tapgrid`; for `tapgrid.local` to work in the network, `sudo apt install avahi-daemon`.
5. **Firewall** (if active, e.g. `ufw`): open ports 80, 443 (HTTPS) and 123/UDP (time for the terminals).
6. **Backup**: in addition to 8.1, export the VM regularly or create snapshots (VirtualBox: **Machine → Take Snapshot**). The VM must run permanently while people clock; set the host's power saving mode and automatic restarts for updates accordingly.

Advantage of the VM: backup and hardware failure are covered by the existing IT. Disadvantage: if the host computer fails, the terminals buffer until it is running again (with 7.6 even across a power failure of the terminals).
