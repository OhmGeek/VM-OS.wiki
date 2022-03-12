Welcome to the VM-OS wiki!

Approximate design of how this works/will work:
1. Compile the linux kernel, with a specific set of build options. (optimised mostly for Qemu itself to start with for testing purposes)
2. Find a simple bootloader, to handle booting (qemu testing doesn't need this, but real hardware will)
3. A custom init script to:
  a. Set up DHCP (get an IP address, if there's a network)
  b. Set up IO devices (keyboard/mouse), if required.
  c. Start up Qemu with a configured VM image, which will run in foreground.
  d. Then loop until Qemu exits, and shutdown the machine (gracefully).

Why?
The goal is to be able to run, on new hardware, many old operating systems (just by providing a VM image). 

The boot time should be fast: we don't need systemd just to run a VM (the VM itself should govern the startup time).

But really, why?
This is a learning experience about operating systems, Linux in general, and VMs. 
