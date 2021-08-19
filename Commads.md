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