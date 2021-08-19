 - Import vDisk to VM
```bash
qm importdisk vmid disk001.vmdk local -format qcow2
```
&nbsp;
 - Prevent Standby when closing laptop LID \
> Enter parameter on system config file
```bash
echo -e "HandleLidSwitch=ignore \nHandleLidSwitchDocked=ignore \nHandleLidSwitchDocked=ignore" >> /etc/systemd/logind.conf
```
> Restart service
```bash
systemctl restart systemd-logind.service
```
&nbsp;
 - FORCE STOP VM
```bash
qm stop vmid
```
 - HDD Passthru
Limited to 6 drives (sata0 to sata5)
1. Identify drives to passthru (sda, sdb, sdc, etc) using:
```bash
lsblk -o +MODEL,SERIAL,WWN
```
2. Note down drives IDs using:
```bash
ls -l /dev/disk/by-id/
```
3. Add drive to vm using(vm must be powered off):
```bash
qm set vmid -backup=no -sata0 /dev/disk/by-id/hddid
```