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
&nbsp;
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
 - Workaround to add additional drives (use at your own risk)
Edit vm configuration file
```bash
nano /etc/pve/qemu-server/vmid.conf
```
For a 6th drive, enter below single line with your HDD ID
```bash
args: -device ahci,id=ahci1,multifunction=on,bus=pci.0,addr=0xb -drive 'file=/dev/disk/by-id/hddid,if=none,id=drive-sata6,format=raw,aio=threads,detect-zeroes=unmap' -device ide-hd,bus=ahci1.1,drive=drive-sata6,id=sata6
```
For a 7th drive, enter below single line with your HDD ID (and so on)
```bash
args: -device ahci,id=ahci1,multifunction=on,bus=pci.0,addr=0xb -drive 'file=/dev/disk/by-id/hddid,if=none,id=drive-sata7,format=raw,aio=threads,detect-zeroes=unmap' -device ide-hd,bus=ahci1.1,drive=drive-sata7,id=sata7
```