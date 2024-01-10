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
- [DHCP4,](vr_dhcp4) a DHCP server implementation (if the usual contextualization doesn't work for you).

## Running Modes for the Virtual Router Appliance


The Virtual Router can be used in two different ways:

* As an OpenNebula Virtual Router. In this mode all the relevant variables can be set by OpenNebula and properly interpolated by the contextualization process.

* As a regular Virtual Machine, either as part of a OneFlow service role or as a standalone VM. In this case, there are some limitations for some of the Virtual Router modules. See the table below.

| Module | Virtual Router Attribute | OneFlow Service Role | Standalone VM |
|--------|--------------------------|--------------------- | ------------- |
| [Keepalive Failover](vr_keepalive) | `ONEAPP_VNF_KEEPALIVED_VRID` | The virtual router ID is generated from the Flow service ID | Should not be used for single VMs |
| [Keepalive LVS](vr_lvs) and [HAProxy](vr_haproxy) | `ONEAPP_VNF_LB[0-9]_IP` | Can use ETHx_IPy | Same as OneFlow |
| | `BACKEND` | there is **no** requirement of setting `BACKEND = "YES"` in `CONTEXT` for each backend VM | Needs to set `BACKEND="YES"` in `CONTEXT` for each backend VM |
| :exclamation:   TODO Others | :exclamation:  | :exclamation: | :exclamation: |
