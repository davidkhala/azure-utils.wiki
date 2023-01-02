## Linux VM Agent
[Code hosted in Github](https://github.com/Azure/WALinuxAgent)

## Clout-init
In addition to the Linux Agent providing provisioning functionality, Azure also provides the option of using cloud-init for some Linux OSes.


## Run-Command
Limitation
- Output is limited to the last 4,096 bytes.
- The minimum time to run a script is about 20 seconds.
- Scripts run by default as an elevated user on Linux.
- You can run one script at a time. (no parallelism)
- The maximum time a script can run is 90 minutes.

## LVM setup
LVM should be used only when it was imported from an on-prem VM. Normally don't recommend using LVM in the cloud as it increases the complexity without benefits. 

- If you wish to expand the root LVM partition this is a [helpful guide](https://www.digitalocean.com/community/tutorials/how-to-use-lvm-to-manage-storage-devices-on-ubuntu-16-04)
- Oracle Linux image on azure has only LVM snapshot, with /boot volume size only 794M




