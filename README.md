*This project has been created as part of the 42 curriculum by mleitao.*

# Instructions

After installing Debian, login as your non-root user and follow the steps bellow.

#### Step 1: Installing `sudo`

```
$ su -
# apt install sudo
# dpkg -l | grep sudo
```

Reboot after this step with:

```
# sudo reboot
```

#### Step 2: Create groups and add your user to them

```
$ sudo addgroup user42
$ sudo adduser <username> user42
$ sudo adduser <username> sudo
```

To verify group membership:

```
$ getent group sudo user42
```

#### Step 3: Install and configure SSH

```
$ sudo apt install openssh-server
```

To verify if it's running:

```
$ sudo service ssh status
```

Change default port and disable root login by editing:

```
$ sudo vi /etc/ssh/sshd_config
```

Find `#Port 22` and change it to `Port 4242` (notice the removal of the hash). \
Find `#PermitRootLogin prohibit-password` and change it to `PermitRootLogin no`.

Restart the SSH service with:

```
$ sudo service ssh restart
```

If you want to connect to your virtual machine via SSH, you will need to port forward it in the settings of your VM in VirtualBox. \
Port forward host port 4241 to guest port 4242, then connect to it via:

```
$ ssh <username>@localhost -p 4241
```

#### Step 4: Install and add rules to UFW

```
$ sudo apt install ufw
```

Enable it:

```
$ sudo ufw enable
```

Allow ssh port:

```
$ sudo ufw allow 4242
```

Check its status:

```
$ sudo ufw status
```

#### Step 5: Change `sudo` policies

Sudo policies are located at `/etc/sudoers.d/sudo_config`. \
The changes this project requires are:
- `passwd_tries`: total tries for entering the sudo password
- `badpass_message`: message that will show when the password failed
- `logfile`: path where the sudo logs will be stored
- `log_input`: logs terminal input for commands run through sudo
- `log_output`: logs terminal output from commands run through sudo
- `iolog_dir`: dir where log_input and log_output will be stored
- `requiretty`: tty becomes required
- `secure_path`: specifies trusted PATH that sudo uses when searching for commands


```
$ cat /etc/sudoers.d/sudo_config
Defaults  passwd_tries=3
Defaults  badpass_message="Wrong password."
Defaults  logfile="/var/log/sudo/sudo_config"
Defaults  log_input
Defaults  log_output
Defaults  iolog_dir="/var/log/sudo"
Defaults  requiretty
Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

#### Step 6: Change password policies

To change password policies, we need to change two files.

First one is located at `/etc/login.defs`. \
Edit `PASS_MAX_DAYS` to 30, `PASS_MIN_DAYS` to 2 and keep `PASS_WARN_AGE` at 7.

```
$ cat /etc/login.defs | grep ^PASS_
PASS_MAX_DAYS	30
PASS_MIN_DAYS	2
PASS_WARN_AGE	7
```

Then edit user password expiry information:

```
$ sudo chage -m2 -M30 -W7 mleitao
$ sudo chage -m2 -M30 -W7 root
```

For the second one, we will need to install `libpam-pwquality`.

```
$ sudo apt install libpam-pwquality
```

The file is located at `/etc/pam.d/common-password`. \
The policies we need to change are:
- `minlen`: defines minimum length
- `ucredit`: uppercase requirement (negative value = minimum required, positive value = maximum allowed)
- `lcredit`: lowercase requirement (same as above)
- `dcredit`: digit requirement (same as above)
- `maxrepeat`: maximum number of consecutive identical characters
- `usercheck`: rejects passwords that contain the username
- `difok`: specifies how many characters must differ from the previous password
- `enforce_for_root`: applies these rules to root user as well

We don't want to apply `difok` to the root user, as stated in the subject. \
For that, we can utilize `pam_succeed_if.so`, that takes a condition and skips the next `requisite` if the condition is satisfied. The condition we care about is `uid=0` or `user=root`, both of them work since root's UID is 0.

```
$ cat /etc/pam.d/common-password
...
password	[success=1 default=ignore]	pam_succeed_if.so uid=0
password	requisite			pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 usercheck=1 difok=7
password	requisite			pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 usercheck=1 enforce_for_root
...
```

Script:
```bash
#!/bin/bash

arch=$(uname -a)

cpu_phy=$(grep "physical id" /proc/cpuinfo | wc -l)
cpu_vrt=$(grep "processor" /proc/cpuinfo | wc -l)

ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_usage=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_prcnt=$(free --mega | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')

disk_total=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_t += $2} END {printf("%.1fGb"), disk_t/1024}')
disk_usage=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_u += $3} END {print disk_u}')
disk_prcnt=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_t += $2} {disk_u += $3} END {printf("%d"), disk_u/disk_t*100}')

cpu_load=$(top -bn1 | grep "Cpu(s)" | grep -oP "\d+\.\d+ id" | awk '{printf "%.1f", 100 - $1}')

last_boot=$(who -b | awk '$1 == "system" {print $3 " " $4}')

lvm_usage=$(if [ $(lsblk | grep "lvm" | wc -l) -gt 0 ]; then echo yes; else echo no; fi)

tcp_conn=$(ss -ta | grep ESTAB | wc -l)

user_log=$(users | wc -w)

ip_addr=$(hostname -I | awk '{print $1}')
mac_addr=$(ip link | grep "link/ether" | awk '{print $2}')

sudo_cmds=$(journalctl -q _COMM=sudo | grep COMMAND | wc -l)

wall "
Architecture: $arch
CPU physical: $cpu_phy
vCPU: $cpu_vrt
Memory Usage: $ram_usage/${ram_total}MB ($ram_prcnt%)
Disk Usage: $disk_usage/${disk_total} ($disk_prcnt%)
CPU load: $cpu_load%
Last boot: $last_boot
LVM use: $lvm_usage
Connections TCP: $tcp_conn ESTABLISHED
User log: $user_log
Network: IP $ip_addr ($mac_addr)
Sudo: $sudo_cmds cmd
"
```

# Description

This project consists on setting up a virtual machine using Debian with a set of services and security features.

This repository contains a [signature.txt](./signature.txt) of the virtual disk image.

### Comparisons


| Feature          | Personal choice   | Alternative | Notes                                                                                           |
| ---------------- | ----------------- | ----------- | ----------------------------------------------------------------------------------------------- |
| Operating System | Debian            | Rocky Linux | Debian is simple, stable and with extensive documentation; Rocky is more enterprise-oriented    |
| Security Module  | AppArmor          | SELinux     | AppArmor is simpler to configure; SELinux is more powerful but also more complex                |
| Firewall         | UFW               | firewalld   | UFW is user-friendly; firewalld provides more advanced rules for enterprises                    |
| Virtualization   | VirtualBox        | UTM         | VirtualBox is widely used and well-documented; UTM is optimized for Apple Sillicon Macs         |








# Resources

- [Debian installation guide](https://www.debian.org/releases/stable/amd64/)
- [`man chage`](https://manpages.debian.org/trixie/passwd/chage.1.en.html)
- [`man cron`](https://manpages.debian.org/trixie/cron/cron.8.en.html)
- [`man ufw`](https://manpages.debian.org/trixie/ufw/ufw.8.en.html)
- [`man pam_pwquality`](https://manpages.debian.org/trixie/libpam-pwquality/pam_pwquality.8.en.html)
- [`man fail2ban`](https://manpages.debian.org/trixie/fail2ban/fail2ban.1.en.html)
- [`man fail2ban-client`](https://manpages.debian.org/trixie/fail2ban/fail2ban-client.1.en.html)
- [crontab guru](https://crontab.guru/)
