Tested with lubuntu 20.04.2 LTS
### Check system support
```sh
egrep -c '(vmx|svm)' /proc/cpuinfo
```
The return value must greater than 0
### Install packages
```sh
sudo apt install qemu-kvm libvirt-clients libvirt-daemon-system bridge-utils virtinst libvirt-daemon virt-manager ovmf -y
```
### Check libvirtd status
```sh
sudo systemctl status libvirtd.service
```

