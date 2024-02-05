# Network Address Translation (NAT)

Virtual Router implements source and destination address translation with two different modes:

* [NAT4](vr_nat4), use this mode when you need the VMs behind the Virtual Router have a private IP and you simply want them to access the Internet through the VR.
* [SDNAT4](vr_sdnat4), use this mode when, apart from accessing the internet, you want to forward all incoming traffic (to specific IP) to a VM behind the VR. This is similar to the DMZ feature of home routers.
