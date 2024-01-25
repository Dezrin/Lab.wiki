How to install VMware ESXi within a Proxmox VM for nested virtualisation. 

## Prerequisites
- VMWare ESXi 7.0.3 Download ISO
- *VMWare ISO uploaded to the local ISO manager within Proxmox*
- Proxmox VM with at least 4vCPU (host) and 6GB Memory

## Proxmox VM Creation
General: 
- Name your VM appropriately

OS: 
- Select your VMWare ISO

System:
- Graphics Card: VMware compatible
- Machine: q35
- BIOS: OVMF (UEFI)
- Add EFI Disk: True
- EFI Storage: <choose preferred>
- Pre-Enroll Keys: True
- Qemu Agent: True

Disks:
- Bus/Device: SATA
- Disk size: Set your preffered amount, recommended: 200GB
- Async IO: Native

CPU:
- Type: Host
- aes: Enable
- Sockets: <match host>
- Cores: 4 minimum

Network:
- Model: VMware vmxnet3

![image.png](https://fb.dezr.in/api/public/dl/SK8oY07r/share/wiki/nested-esxi/pxmx-config.png)

## Complete the VMWare setup from within the Proxmox VM's console

![image.png](https://fb.dezr.in/api/public/dl/AHYTHfaZ/share/wiki/nested-esxi/esx-install1.png)

![image.png](https://fb.dezr.in/api/public/dl/vm54vORN/share/wiki/nested-esxi/esx-install2.png)

![image.png](https://fb.dezr.in/api/public/dl/zV63tRQf/share/wiki/nested-esxi/esx-install-complete.png)