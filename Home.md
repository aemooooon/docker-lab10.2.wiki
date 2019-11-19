## Comparison of emulation, full virtualization, paravirtualization
### Emulation
Emulation is where the hypervisor emulates a certain piece of hardware that it presents to the guest VM, regardless of what the actual physical hardware is. 
* Advantages: portable, widest hardware compatibility. 
* Disadvantages: Worst user experience and performance.

### Full virtualization
Full virtualization is that the virtual machine simulates hardware to allow an unmodified guest OS to be run in isolation. each guest OS is unaware of each other.
* Advantages: truly isolated, much security.
* Disadvantages: 

### Paravirtualization
Paravirtualization does not need to simulate the hardware for the virtual machines. The hypervisor is installed on a physical server and a guest OS is installed on hypervisor.
* Advantages: good image portability, access hardware directly
* Disadvantages: complex driver architecture, compatibility is limited by the vendors

Operating system-level virtualization also knowns as “containerization”. 