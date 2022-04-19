<a href="https://micro-colocation.com"><img src="https://github.com/examesh/Micro-Colocation/raw/main/data/Logo1.blue.png" width="30%" height="30%"></a>


**[Micro-Colocation.com](https://micro-colocation.com) - Your green colocation for Raspberry, Jetson Nano and similar SBCs.**

<br>

Because your green [Micro Colocation](https://micro-colocation.com) is part of the wild Internet, your operating system and applications must be secured accordingly. The following steps use [Debian](https://www.debian.org/) ([Raspberry Pi OS](https://www.raspberrypi.com/software/)) and should be the **MINIMUM** to protect your system!


<br>

## Linux Hardening: 5 Basic Rules

**1. Choose a suitable Linux distribution:**

It should only contain the packages that are really needed, less is more! For example, a colocation server will rarely need an X11 GUI that also launches dozens of services like the printer daemon cups. So in most cases you should install the [*Lite* instead of the *Desktop/Full*](https://www.raspberrypi.com/software/operating-systems/) distribution variant.


![Raspberry Pi OS Image Selection](https://raw.githubusercontent.com/examesh/Micro-Colocation/main/data/Installer1.png)


**2. After Installation, make sure the system is up to date:**

```txt
$ sudo apt update
...
$ sudo apt upgrade
...
$ sudo reboot        # optional if necessary
```


**3.  Disable unnecessary hardware features:**

For example, a colocation system will not need wifi and bluetooth support. To deactivate it at Raspberry Pi 3 and 4:

```txt
# disable wifi and bluetooth hardware
$ sudo nano /boot/config.txt  # open editor and ...
...
# add these lines to the beginning of the file 
dtoverlay=disable-wifi
dtoverlay=disable-bt
...
# optional: disable rfkill check on login
$ sudo mv /etc/profile.d/wifi-check.sh /etc/profile.d/wifi-check.sh.disabled

# disable bluetooth service
$ systemctl list-unit-files | grep bluetooth
bluetooth.service  enabled  enabled        # bluetooth service is enabled
$ sudo systemctl disable bluetooth         # disable service
```


**4. Check your sshd configuration, especially for password/pubkey and root access:**

```txt
$ sudo sshd -T
...
PasswordAuthentication no             # disable password authentication
#PasswordAuthentication yes           # or enable password authentication
...
PubkeyAuthentication yes              # enable pubkey authentication
#PubkeyAuthentication no              # or disable pubkey authentication
...
PermitRootLogin no                    # disable root login
#PermitRootLogin prohibit-password    # or allow pubkey for root login
#PermitRootLogin yes                  # or allow password and pubkey for root login
...
```

These are the basics, reading the [manpage](https://man.openbsd.org/sshd_config) and optimizing /etc/ssh/sshd_config is always a good idea. To activate the new settings run:

```txt
$ sudo sshd -t && echo ok || echo error   # check config: should print "ok"
$ sudo systemctl restart ssh              # restart sshd
```

And if not already done, set strong passwords for all users, especially for root:

```txt
$ sudo passwd pi
...
$ sudo passwd root
...
```


**5.  Avoid unnecessary/unprotected (network) services:**

```txt
$ netstat -6 -lpntu                           # show listening IPv6 TCP/UDP services
... 
$ netstat -4 -lpntu                           # show listening IPv4 TCP/UDP services
...

# perhaps also helpful:
$ systemctl list-unit-files --state=enabled   # list enabled services
...
$ ps axjf                                     # list current processes as tree (to check dependencies)
...
```

Taking dependencies into account, stop all unnecessary processes. The netstat commands should only list really needed services. Local firewall ([iptables](https://en.wikipedia.org/wiki/Iptables)) rules and/or security relevant parameters must be activated for all remaining, see the sshd example above. Most services will be started by [systemd](https://en.wikipedia.org/wiki/Systemd) which is managed by the [systemctl](https://www.freedesktop.org/software/systemd/man/systemctl.html) command. If you have a static IP configuration, you should always [[disable dhcpcd|IPv6#static-ipv6-configuration]]. And you can disable a perhaps running avahi-daemon as follows:

```txt
$ sudo systemctl stop avahi-daemon             # stop service
$ sudo systemctl stop avahi-daemon.socket      #   including its socket
$ systemctl status avahi-daemon
...
Active: inactive (dead) ...                    # service is stopped       
...
$ sudo systemctl disable avahi-daemon          # disable service
$ sudo systemctl disable avahi-daemon.socket   #   including its socket
$ systemctl is-enabled avahi-daemon            # service will not start after system reboot
disabled
```

For example, if you plan a [Micro Colocation](https://micro-colocation.com) file server that communicates exclusively via rsync over SSH, then sshd should be the only listening process:

```txt
$ sudo netstat -lpntu          # show listening TCP/UDP services
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::22                   :::*                    LISTEN      948/sshd: /usr/sbin
```
