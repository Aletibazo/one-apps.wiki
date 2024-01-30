[//]: # ( vim: set wrap : )

# DHCP4

This feature implements [OpenNebula-compatible](https://github.com/OpenNebula/addon-kea-hook-onelease4) DHCP server.

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH1_VIP0 = "172.20.0.123",
  ...
  ONEAPP_VNF_DHCP4_ENABLED    = "YES",
  ONEAPP_VNF_DHCP4_INTERFACES = "eth1",
  ONEAPP_VNF_DHCP4_DNS        = "172.20.0.123",
  ONEAPP_VNF_DHCP4_GATEWAY    = "172.20.0.123",
  ONEAPP_VNF_DHCP4_ETH1       = "172.20.0.0/24:172.20.0.200-172.20.0.250", # define a custom DHCP range
  ...
]
```

> [!NOTE]
> The MAC address for particular NIC is constructed as a concatenation of `02:00` (default) prefix followed by hexadecimal representation of the allocated IPv4 address `01:02:03:04` (e.g., for `1.2.3.4`). The assigned MAC address **must** match `ONEAPP_VNF_DHCP4_MAC2IP_MACPREFIX`, otherwise **no** IPv4 address will be assigned.

## Context Configuration Attributes

| Parameter                           | Default  | Description                                                       |
|:------------------------------------|:---------|:------------------------------------------------------------------|
| `ONEAPP_VNF_DHCP4_ENABLED`          | `NO`     | Enable/Disable DHCP4 feature (`YES/NO`)                           |
| `ONEAPP_VNF_DHCP4_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                       |
| `ONEAPP_VNF_DHCP4_AUTHORITATIVE`    | `YES`    | Server authoritativity (`YES/NO`)                                 |
| `ONEAPP_VNF_DHCP4_LEASE_TIME`       | `3600`   | DHCP lease time (`seconds`)                                       |
| `ONEAPP_VNF_DHCP4_DNS`              | none     | Default nameserver (`IP address`)                                 |
| `ONEAPP_VNF_DHCP4_GATEWAY`          | none     | Default gateway (`IP address`)                                    |
| `ONEAPP_VNF_DHCP4_MAC2IP_ENABLED`   | `YES`    | Enable/Disable MAC-to-IP translation (`YES/NO`)                   |
| `ONEAPP_VNF_DHCP4_MAC2IP_MACPREFIX` | `02:00`  | 2-bytes OpenNebula MAC prefix for MAC-to-IP translation           |
|                                     |          |                                                                   |
| `ONEAPP_VNF_DHCP4_ETHx`             | none     | Custom interface subnet/pool range (`<CIDR>:<start IP>-<end IP>`) |
| `ONEAPP_VNF_DHCP4_ETHx_DNS`         | none     | Custom interface pool DNS (`<IP> ...`)                            |
| `ONEAPP_VNF_DHCP4_ETHx_GATEWAY`     | none     | Custom interface pool gateway (`<IP> ...`)                        |
| `ONEAPP_VNF_DHCP4_ETHx_MTU`         | none     | Custom interface pool MTU option (`integer`)                      |

## IP / VIP / EP interpolation for ETHx\_GW / ETHx\_DNS

Similarly to [IP / VIP / EP Placeholders](vr_balancing#ip--vip--ep-placeholders) same logic is reused by the DHCP4 feature. You can use the same placeholders for defining GW / DNS values, for example:

```dosini
CONTEXT = [
    ...
    ONEAPP_VNF_DHCP4_ENABLED    = "YES",
    ONEAPP_VNF_DHCP4_INTERFACES = "eth1",

    ONEAPP_VNF_DHCP4_GATEWAY = "<ETH1_EP0>", # the "global" default
    ONEAPP_VNF_DHCP4_DNS     = "1.1.1.1",    # the "global" default

    ONEAPP_VNF_DHCP4_ETH1_GATEWAY = "<ETH1_VIP0>",
    ONEAPP_VNF_DHCP4_ETH1_DNS     = "<ETH1_VIP0>",
    ...
]
```
