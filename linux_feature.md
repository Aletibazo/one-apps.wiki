## Guest Network Configuration

The context scripts provide flexibility in selecting the guest network management service, responsible for assigning IP addresses, configuring routes, and initializing interfaces within the guest OS. By setting the context variable `NETCFG_TYPE`, users can choose from various network configuration types. The default behavior, when `NETCFG_TYPE` is empty, involves autodetection to determine the most suitable configuration type for the platform.

The available network configuration types include:

- `bsd`: Configures FreeBSD network settings.
- `interfaces`: Sets up Debian-style configurations in `/etc/network/interfaces`.
- `netplan`: For Netplan configurations. Users can further specify the renderer via the `NETCFG_NETPLAN_RENDERER` context variable, choosing from:
  - Empty or `networkd` (default) for systemd-network.
  - `NetworkManager` for NetworkManager.
- `networkd`: Configures systemd-networkd.
- `nm`: Manages NetworkManager.
- `scripts`: Sets up legacy Red Hat-style configurations via `/etc/sysconfig/network-scripts/ifcfg-ethX` files.

Users can also customize the method for configuring interface IP addresses through the NIC attribute `METHOD` for IPv4 and `IP6_METHOD` for IPv6. The supported methods include:

For IPv4:
- Empty or `static`: Assigns static addresses based on context variables.
- `dhcp`: Utilizes DHCPv4.
- `skip`: Bypasses IPv4 configuration.

For IPv6:
- Empty or `static`: Assigns static addresses based on context variables.
- `auto`: Enables SLAAC (Stateless Address Autoconfiguration).
- `dhcp`: Facilitates SLAAC and DHCPv6.
- `disable`: Turns off IPv6 within the guest.
- `skip`: Skips IPv6 configuration.

It's important to note that selectable configuration types and IP configuration methods are **limited to the following specific platforms**:

| Platform                                                      | Network Type (`NETCFG_TYPE`)              |
|---------------------------------------------------------------|-------------------------------------------|
| Alpine Linux 3.15+                                            | `interfaces`                              |
| ALT Linux p9, p10                                             | `networkd`, `nm`                          |
| Amazon Linux 2                                                | `scripts`                                 |
| Debian 10+                                                    | `interfaces`, `netplan`, `nm`, `networkd` |
| Devuan 3,4                                                    | `interfaces`                              |
| Fedora 36+                                                    | `scripts`, `nm`, `networkd`               |
| FreeBSD 12+                                                   | `bsd`                                     |
| openSUSE 15                                                   | `scripts`                                 |
| RHEL-like 7 (CentOS, Oracle Linux)                            | `scripts`                                 |
| RHEL-like 8 (CentOS, Oracle/Rocky/AlmaLinux)                  | `nm`, `scripts`, `networkd`               |
| RHEL-like 9 (CentOS Stream 9, Oracle/Rocky/AlmaLinux)         | `nm`, `networkd`                          |
| Ubuntu 20.04, 22.04                                           | `netplan`, `networkd`, `nm`, `interfaces` |

(other platforms not listed above are not supported for using `NETCFG_TYPE` nor `METHOD`/`IP6_METHOD`!):

Known Issues:

- Alpine Linux: `IP6_METHOD=dhcp` runs DHCPv4 client instead of DHCPv6,
- Debian 10: `NETCFG_TYPE=netplan` with **networkd** doesn't configure IPv6 (only) SLAAC (`IP6_METHOD=auto`) when no IPv4 is configured,
- Debian/Ubuntu: `NETCFG_TYPE=netplan` with **NetworkManager** might not configure IPv6 SLAAC (`IP6_METHOD=auto`) for hot-plugged interfaces,
- Debian 10 and Ubuntu 18.04, 20.04: might trigger DHCPv6 with `IP6_METHOD=auto`
  - on `NETCFG_TYPE=netplan` with **networkd**,
  - on `NETCFG_TYPE=networkd`.

