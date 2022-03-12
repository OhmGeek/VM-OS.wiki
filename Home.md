Welcome to the VM-OS wiki!

## Approximate design of how this works/will work:
1. Compile the linux kernel, with a specific set of build options. (optimised mostly for Qemu itself to start with for testing purposes)
2. Find a simple bootloader, to handle booting (qemu testing doesn't need this, but real hardware will)
3. A custom init script to:
  a. Set up DHCP (get an IP address, if there's a network)
  b. Set up IO devices (keyboard/mouse), if required.
  c. Start up Qemu with a configured VM image, which will run in foreground.
  d. Then loop until Qemu exits, and shutdown the machine (gracefully).

## Why?
The goal is to be able to run, on new hardware, many old operating systems (just by providing a VM image). 

The boot time should be fast: we don't need systemd just to run a VM (the VM itself should govern the startup time).

## But really, why?
This is a learning experience about operating systems, Linux in general, and VMs. 


## Log of getting this built:
This section will be split/will be separated later into a write up. This contains various notes of issues/improvements throughout.

1. Unable to mount root fs on unknown block

![Unable to mount root fs](https://user-images.githubusercontent.com/3812489/158016432-cd8b0ddb-a9dd-4acf-8366-7b2a294133dd.png)

This confused me slightly: seems as though the root fs isn't set up properly/in the right format, but the question is: how to fix this?

https://unix.stackexchange.com/questions/67462/linux-kernel-is-not-finding-the-initrd-correctly

In general, while this might work, there's probably an easier way: create a GZIP file containing the file system structure.



