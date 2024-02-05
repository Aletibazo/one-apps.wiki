# Network Address Translation (NAT)

The Virtual Router implements source and destination address translation with two distinct modes:

- **[NAT4](vr_nat4):** Use this mode when the VMs behind the Virtual Router have private IP addresses, and your goal is to enable their internet access through the Virtual Router.

- **[SDNAT4](vr_nat4):** Choose this mode when, in addition to internet access, you want to redirect all incoming traffic (targeting specific IP addresses) to a VM located behind the Virtual Router. This functionality is similar to the DMZ feature found in home routers.
