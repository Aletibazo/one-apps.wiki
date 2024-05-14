[//]: # ( vim: set wrap : )

# Overview

The VR in OpenNebula is a solution to common problems regarding management of VNETs. The solution itself consists of two parts: the `Service Virtual Router` deployed as a set of VMs (which we describe here), then some crucial logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several featurealities the VR brings:

- [Keepalive Failover,](vr_keepalive) High-Availability for the `Service Virtual Router` itself.
- [Router4,](vr_router4) to fine control routing between your virtual networks.
- [NAT4,](vr_nat4) so you can enable your private virtual networks to reach the Internet.
- [HAProxy Load Balancer,](vr_balancing) a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- [Keepalive LVS Load Balancer,](vr_balancing) so called layer4 switching, a high-performance load-balancing solution.
- [SDNAT4,](vr_sdnat4) a public to private, private to public IP address mapping (SNAT + DNAT).
- [DNS,](vr_dns) a DNS recursor (to provide DNS to isolated virtual networks).
- [DHCP4,](vr_dhcp4) a DHCP server implementation (if the usual contextualization doesn't work for you).
- [WireGuard,](vr_wg) a simple and lightweight VPN server to securely connect to OpenNebula virtual networks. 
