# Virtual machines and hypervisors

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

Notes: Xen could be both Full or Para depends on the hypervisor whether modified.
Operating system-level virtualization also knowns as “containerization”. 

## Hosted and bare-metal virtualization
### Bare-metal virtualization hypervisors
Bare-metal does not require admins to install a server OS first which means the hypervisor has direct access to hardware resources.
* Advantages: high performance, scalability, and stability
* Disadvantages: hardware support more limited
* Examples: VMware ESX AND ESXi, Microsoft Hyper-V, Citrix Systems XenServer

### Hosted virtualization hypervisors
Hosted hypervisor requires admins to install an OS on hardware first.
* Advantages: better hardware compatibility
* Disadvantages: worse performance than Bare-metal
* Examples: VMware Workstation, VirtualBox

## Components that comprise a guest VM
1. A “disk” for the guest system(Logical volume)
2. An operating system kernel for the hypervisor to run(Ubuntu installer)
3. A configuration file(vm01.cfg)

## VM images
VM image is a reusable resource that we use to create virtual instances.

## Dom0 and DomU guests
* __Dom0__ is a management interface that typically runs a Linux OS and works with the hypervisor and its guest domains. It started as soon as a Xen host is booted. It has direct access to the physical hardware and has native drivers for it. It then presents simplified abstract drivers to DomU guests.
* __DomU__ is regular guests run in unprivileged domains.

## Networking for Xen guests
There are three ways to provide networking to guests. Bridged networking, Routing, NAT. Bridged networking is the default.

## Backend and frontend network drivers
The Backend network driver usually resides in the backend domain(typically Dom0), and the Frontend network driver resides int he frontend domain(typically DomU). They create a similar pair of devices for each virtual network interface.

## Bridged vs. routed networking
Bridged is the default Xen configuration that uses bridging within the backend domain (typically domain 0) to allow all domains to appear on the network as individual hosts. The backend virtual network devices are added to this bridge along with a physical Ethernet device to provide connectivity off the host

In a routed network configuration a point-to-point link is created between the backend domain (typically domain 0) and each domU virtual network interface. Because routes are created dynamically as domains are created it is usually necessary for each guest network interface to have a known static IP address.

## Volumes
The volume provides additional disk storage for guests(DomU), especially to create storage options not linked to a particular guest instance.

# Managed cloud services

## Pros and cons of managed services vs. self-hosting


## Operational consequences of cloud services


## Networking of cloud-hosted VMs


## Floating IP addresses


## Cloud service APIs and SDKs


## OpenStack’s Python SDK


## Terraform
1. Terraform is a tool for building, changing, and versioning infrastructure safely and efficiently. Terraform can manage existing and popular service providers as well as custom in-house solutions. 
2. The infrastructure Terraform can manage includes low-level components such as compute instances, storage, and networking, as well as high-level components such as DNS entries, SaaS features, etc. 
3. Terraform generates an execution plan describing what it will do to reach the desired state, and then executes it to build the described infrastructure. As the configuration changes, Terraform is able to determine what changed and create incremental execution plans which can be applied.

# Containers

## Comparison of containers vs. VMs
__VMs__ allowing physical machines to run multiple operating systems and multiple isolated apps, it uses the physical machine's underlying infrastructure through hypervisor that imitates dedicated hardware. 

__Containers__ allows developers to minimize the resources they need by only packaging an application and its exact dependencies. Instead of running on a hypervisor the containers run on top of a container runtime environment which is installed on an operating system. While VMs use virtualized hardware, containers use underlying resources of the host operating system.

## Container images


## Image creation


## Image repositories


## Volumes and bind mounts


## Networking in Docker


## Docker Compose


## Docker Swarm


## Kubernetes components


## Kubernetes pods


## Kubernetes service objects


## Service deployments with containers

