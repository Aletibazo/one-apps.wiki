[//]: # ( vim: set wrap : )

# Overview

The VR in OpenNebula is a solution to common problems regarding management of VNETs. The solution itself consists of two parts: the `Service Virtual Router` deployed as a set of VMs (which we describe here), then some crucial logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several featurealities the VR brings:

- [Keepalive Failover,](vr_keepalive) High-Availability for the `Service Virtual Router` itself.
- [Router4,](vr_router4) to fine control routing between your virtual networks.
- [NAT4,](vr_nat4) so you can enable your private virtual networks to reach the Internet.
- [HAProxy Load Balancer,](vr_haproxy) a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- [Keepalive LVS Load Balancer,](vr_lvs) so called layer4 switching, a high-performance load-balancing solution.
- [SDNAT4,](vr_sdnat4) a public to private, private to public IP address mapping (SNAT + DNAT).
- [DNS,](vr_dns) a DNS recursor (to provide DNS to isolated virtual networks).
- [DHCP4,](vr_dhcph4) a DHCP server implementation (if the usual contextualization doesn't work for you).

## Running inside OneFlow

The VR image can be deployed as a normal VM or even inside an OneFlow service.

> [!NOTE]
> When running as a VM, variables `ONEAPP_VNF_KEEPALIVED_VRID` or `ONEAPP_VNF_KEEPALIVED_ETHx_VRID` **must** be provided manually. [See the failover section for more information](vr_keepalive)

> [!NOTE]
> When running inside OneFlow, both **dynamic** HAProxy / LVS features source their config from OneFlow (via OneGate) instead. In such case (unlike the VR mode), there is **no** requirement of setting `CONTEXT = [ ..., BACKEND = "YES", ... ]` for each backend VM. See [the HAProxy section](vr_haproxy) and [the LVS section](vr_lvs) for more information.
