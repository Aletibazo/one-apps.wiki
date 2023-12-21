# Guest Contextualization Features

The OpenNebula contextualization process plays a pivotal role in configuring various aspects of the VM guest during boot time. Leveraging information from the VM within the OpenNebula cloud, this package ensures streamlined integration. The OpenNebula contextualization process enables users to:

* Configure guest networking and hostname settings.
* Set up user credentials for seamless VM access.
* Define the system timezone.
* Resize disk partitions as needed.
* Execute custom actions during boot.


## Guest Network Configuration

OpenNebula does not rely on a DHCP server to configure networking in the Virtual Machines. To do this configuration it injects the network information in the contextualization section. This is done with option ``NETWORK = "YES"``. When OpenNebula finds this option it adds the IP information for each of the network interfaces configured plus extra information that resides in the Virtual Network template, like DNS, gateway and network mask.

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

## User Credentials

One of the other very important things you have to configure is user credentials to connect to the newly created Virtual Machine. For linux base images we recommend to use SSH public key authentication and using it with OpenNebula is very convenient.

The first thing the users should do its to add their SSH public key (or keys) to its OpenNebula user configuration. This can be done in the Settings section of the web interface or using the command line interface.

Then in the Virtual Machine Template we add the option:

    CONTEXT = [
        SSH_PUBLIC_KEY = "$USER[SSH_PUBLIC_KEY]"
    ]

Using this system the new Virtual Machines will be configured with the SSH public key of the user that instantiated it.

You can also use the options ``USERNAME`` and ``PASSWORD`` to create and set the password of an initial administrator.

    CONTEXT = [
        USERNAME = "Administrator",
        PASSWORD = "VeryComplexPassw0rd"
    ]

:green_book: This password is encrypted in the virtual machine and in the virtual machine template.

## Execute Scripts on Boot

To be able to execute commands on boot, for example, to install some software, you can use the option ``START_SCRIPT``. When this option is used a new file that contains the value of the option will be created and executed.

This can be any scripting language as long as it is installed in the base image and the proper shebang line is set (shell scripts don't need shebang).

In this example some commands will be executed using ``bash`` shell that will install the package ``ntpdate`` and set the time.

    CONTEXT = [
        START_SCRIPT = "#!/bin/bash
    yum update
    yum install -y ntpdate
    ntpdate 0.pool.ntp.org"
    ]

To add more complex scripts you can also use the option ``START_SCRIPT_BASE64``. This option gets a base64 encoded string that will be decoded before writing the temporary script file.

## File system configuration

OpenNebula allows resizing VM disk images before starting it, so you can provide light base images for users. In this case you can instruct the context packages to grow the file systems to match the new disk size. In particular you can add to the ``CONTEXT`` section the following options:

* ``GROW_ROOTFS`` to automatic growing of the root filesystem.
* ``GROW_FS`` to specify mountpoints to grow (e.g.: ``/mnt/disk /data``) 

Also you can skip the auto-mounting of any found swap device with ``IGNORE_SWAP``. Note this this does **not** affect swap defined in ``/etc/fstab``.

## Other system configuration

The following ``CONTEXT`` attributes let you configure additional aspects of the guest:

* ``TIMEZONE``: Time zone to set. The name must match the zone file name relative to ``/usr/share/zoneinfo/`` (e.g. ``US/Central``)
* ``SET_HOSTNAME``: The is parameter value will be the hostname of the VM. Alternatively add ``DNS_HOSTNAME = "YES"`` to context to to set the VM hostname to the reverse dns name from the first IP.

OneGate Token
-------------

OpenNebula has a centralized service to share data between Virtual Machines and the main daemon, useful to set monitoring information that can be gathered inside the VM and configuration data. To access this service the VM needs a security token, simply add ``TOKEN = "YES"`` in the contextualization section to include it.

