Check system support\
`$ egrep -c '(vmx|svm)' /proc/cpuinfo`\
The return value must greater than 0\
\
Install package\
`$ sudo apt install qemu-kvm libvirt-clients libvirt-daemon-system bridge-utils virtinst libvirt-daemon virt-manager ovmf -y`\
\
Check libvirtd status\
`$ sudo systemctl status libvirtd.service`

