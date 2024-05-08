[//]: # ( vim: set wrap : )

# WireGuard VPN

[WireGuard is a simple and lightweight VPN](https://www.wireguard.com/). WireGuard allows you to can connect to an OpenNebula virtual networks through an untrusted network. WireGuards relies on cryptographic keys to create secure tunnels between peers. When the WireGuard module is enabled, the Virtual Router will manage these keys and configuration all peers involved.

In this guide we'll refer to the following concepts: 

- **Peer**. Devices linked via point-to-point VPN tunnels. Peers includes both the virtual router and the clients aiming to join the OpenNebula private network.
- **Public network**. Represents the external, untrusted network interconnecting the peers.
- **Private network**. This is the OpenNebula virtual network you want to connect to.
- **Peer network**. In addition to public network IP addresses, peers uses special IP addresses to communicate. The peer network refers to this address space. 

> [!IMPORTANT]
> The Peer network operates internally within WireGuard and does not require the creation of an associated OpenNebula virtual network or NIC.

The following figure depicts the basic LAN topology assumed by the module:

```
           ┌────┐    ┌────┐     ┌─ ── ── ── ─── ─┐
           │Peer│    │Peer│     │ Peer subnet    │
           └─┬──┘    └──┬─┘                       
             │          │       │ 169.254.33.0/24│
        ┌─  ─┼─  ── ── ─┼─ ── ──┴── ── ── ── ── ─┘
        │    │          │                         
          ┌──┴──────────┴───┬──────────────┐      
        │ │                 │public network│      
      ┌─┴─┴┐                └──────────────┘      
┌─────┤eth0├─────┐                                
│     └────┘     │                                
│                │                                
│ Virtual Router │                                
│                │                                
│     ┌────┐     │              ┼                 
└─────┤eth1├─────┘                                
      └──┬─┘                                      
         │                                        
         └─┬─────────┬──────┬────────────────┐    
           │         │      │private network │    
           │         │      │                │    
         ┌─┴──┐    ┌─┴──┐   │192.168.1.0/24  │    
         │ VM │    │ VM │   └────────────────┘    
         └────┘    └────┘                         
```

## Quick Start

### Virtual Router Configuration

The simplest way to enable the WireGuard module is to include the following attributes in the ``CONTEXT`` section of the associated VM template:

```
    CONTEXT = [
       ...
        ONEAPP_VNF_WG_ENABLED       = "YES",
        ONEAPP_VNF_WG_INTERFACE_OUT = "eth0",
        ONEAPP_VNF_WG_INTERFACE_IN  = "eth1",
       ...
    ]
```

Simply set the interfaces connected to the **public network** (``ONEAPP_VNF_WG_INTERFACE_OUT``) and to the **private network** (``ONEAPP_VNF_WG_INTERFACE_IN``). 

### Client Configuration

Once the virtual router is running you can grab each peer configuration from the associated VM template. The configuration is stored as ``ONEAPP_VNF_WG_PEER<number>``, e.g. ``ONEAPP_VNF_WG_PEER0`` for the first peer. Foe example, let us consider the following router:

```shell
$ onevm list
  ID USER     GROUP    NAME                                 STAT  CPU     MEM HOST                           TIME
...
  27 oneadmin oneadmin vrouter_base_service                 runn  0.1   1024M alma9-kvm-3                0d 00h41
```

You can get the configuration with:

```shell
$ onevm show -j 27 | jq -r '.VM.USER_TEMPLATE.ONEAPP_VNF_WG_PEER1|@base64d' > wg0.conf
$ cat wg0.conf
[Interface]
Address    = 169.254.33.3/24
PrivateKey = SGRNU+K6IojzpAVK/PoVTgtR88EskRnLyyTbkBnPbFg=

[Peer]
Endpoint     = 192.168.150.100:51820
PublicKey    = JhxZynn2cJSfqOO92f3aQvqBR6ksDN1Td9CA6jVd/G4=
PresharedKey = bE+zJ2AYzdjMv085O82eOB1Gn82wBxtlcUDy7JY5T0Q=
AllowedIPs   = 192.168.101.0/24
```
This file can be sent to the peer so she can create the VPN tunnel by simply running ``wg-quick up wg0.conf``

> [!NOTE]
> By default the virtual router will configure 5 peers, from ``ONEAPP_VNF_WG_PEER0`` to ``ONEAPP_VNF_WG_PEER4``

## Configuration Attributes

### Peer Configuration

### Module Context Attributes

All module configuration attributes are set from the virtual router definition, you can override default settings by defining them in the context section of the associated VM template.