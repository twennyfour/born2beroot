*This project has been created as part of the 42 curriculum by mleitao.*

# Instructions

// TODO

# Description

// TODO

debian vs rocky
apparmos vs selinux
ufw vs firewalld
virtualbox vs utm

password policies (/etc/pam.d/common-password):
- `minlen`: defines minimum length
- `ucredit`: uppercase (negative sign for at least, positive for maximum)
- `lcredit`: lowercase (same as above)
- `dcredit`: digit (same as above)
- `maxrepeat`: maximum consecutive identical characters
- `reject_username`: rejects passwords that contain the username
- `difok`: defines how many characters must be different from old password
- `enforce_for_root`: applies rules to root too

sudo policies (/etc/sudoers.d/sudo_config):
- `passwd_tries`: total tries for entering the sudo password
- `badpass_message`: message that will show when the password failed
- `logfile`: path where the sudo logs will be stored
- `log_input`: logs terminal input for commands run through sudo
- `log_output`: logs terminal output from commands run through sudo
- `iolog_dir`: dir where log_input and log_output will be stored
- `requiretty`: tty becomes required
- `secure_path`: specifies trusted PATH that sudo uses when searching for commands

script:

```bash
$ cat monitoring.sh
#!/bin/bash

arch=$(uname -a)

cpu_phy=$(grep "physical id" /proc/cpuinfo | wc -l)
cpu_vrt=$(grep "processor" /proc/cpuinfo | wc -l)

ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_usage=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_prcnt=$(free --mega | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')

disk_total=$(df -h --total | grep total | awk '{print $2}')
disk_usage=$(df -h --total | grep total | awk '{print $3}')
disk_prcnt=$(df -h --total | grep total | awk '{printf("%d"), $3/$2*100}')

cpu_idle=$(vmstat 1 2 | tail -1 | awk '{print $15}')
cpu_load=$(expr 100 - $cpu_idle)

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
Disk Usage: $disk_usage/${disk_total}b ($disk_prcnt%)
CPU load: $cpu_load%
Last boot: $last_boot
LVM use: $lvm_usage
Connections TCP: $tcp_conn ESTABLISHED
User log: $user_log
Network: IP $ip_addr ($mac_addr)
Sudo: $sudo_cmds cmd
"
```


# Resources

// TODO
