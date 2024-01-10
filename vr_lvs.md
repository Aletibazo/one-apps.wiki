[//]: # ( vim: set wrap : )

# Keepalived: LVS Load Balancer

To define a **static** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_LB_ENABLED         = "YES",
  ONEAPP_VNF_LB_ONEGATE_ENABLED = "NO", # Disable "dynamic" load-balancing.

  ONEAPP_VNF_LB0_IP        = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_LB0_PORT      = "80",
  ONEAPP_VNF_LB0_PROTOCOL  = "TCP",
  ONEAPP_VNF_LB0_METHOD    = "NAT",
  ONEAPP_VNF_LB0_SCHEDULER = "rr", # "Round-robin".

  ONEGATE_VNF_LB0_SERVER0_HOST = "172.20.0.104",
  ONEGATE_VNF_LB0_SERVER0_PORT = "8080",
  ...
]
```

To define a **dynamic** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_LB_ENABLED         = "YES",
  ONEAPP_VNF_LB_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_LB0_IP        = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_LB0_PORT      = "80",
  ONEAPP_VNF_LB0_PROTOCOL  = "TCP",
  ONEAPP_VNF_LB0_METHOD    = "NAT",
  ONEAPP_VNF_LB0_SCHEDULER = "rr", # "Round-robin".
  ...
]
```

To dynamically add a backend, execute from inside of the backend VM:

```shell
$ onegate vm update --data "ONEGATE_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
$ onegate vm update --data "ONEGATE_LB0_PORT=80"
$ onegate vm update --data "ONEGATE_LB0_SERVER_HOST=172.20.0.104"
$ onegate vm update --data "ONEGATE_LB0_SERVER_PORT=8080"
```

> [!NOTE]
> The `ONEGATE_LB0_IP` / `ONEGATE_LB0_PORT` pair **must** match `ONEAPP_VNF_LB0_IP` / `ONEAPP_VNF_LB0_PORT`, otherwise LVS will **not** be dynamically reconfigured.

> [!NOTE]
> Backend VMs **must** have the `CONTEXT = [ ..., BACKEND = "YES", ... ]` setting defined, otherwise LVS will **not** be reconfigured.

> [!NOTE]
> Both VR and backends **must** be attached to the same VNET, either **directly** or **nested** via a [`reservation`](https://docs.opennebula.io/stable/management_and_operations/network_management/self_provision.html#reservations).

> [!NOTE]
> You can define backends statically and dynamically at the same time, they will be merged together.

## Context Configuration Attributes


| Parameter                               | Default        | Description                                                          |
|:----------------------------------------|:---------------|:---------------------------------------------------------------------|
| `ONEAPP_VNF_LB_ENABLED`                 | `NO`           | Enable/Disable LB feature (`YES/NO`)                                 |
| `ONEAPP_VNF_LB_ONEGATE_ENABLED`         | `NO`           | Enable/Disable dynamic real servers via OneGate (`YES/NO`)           |
| `ONEAPP_VNF_LB_INTERFACES`              | all NICs       | List of NICs to listen on (`<[!]ethX> ...`)                          |
| `ONEAPP_VNF_LB_REFRESH_RATE`            | `30`           | Refresh rate between updates of the pool of real servers (`seconds`) |
| `ONEAPP_VNF_LB_FWMARK_OFFSET`           | `10000`        | Default starting firewall mark for LVS/IPVS                          |
|                                         |                |                                                                      |
| `ONEAPP_VNF_LB[0-9]_IP`                 | none           | **Mandatory**: Load balanced IP address                              |
| `ONEAPP_VNF_LB[0-9]_PORT`               | none           | **Mandatory**: IP port to specify connection                         |
| `ONEAPP_VNF_LB[0-9]_PROTOCOL`           | `UDP`          | IP protocol to specify connection (`TCP or UDP`)                     |
| `ONEAPP_VNF_LB[0-9]_METHOD`             | `NAT`          | LVS/IPVS method (`NAT or DR`)                                        |
| `ONEAPP_VNF_LB[0-9]_SCHEDULER`          | `wlc`          | LVS/IPVS scheduler                                                   |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_HOST`   | none           | Real server address (`IP or hostname`)                               |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_PORT`   | none           | Real server port                                                     |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_WEIGHT` | `1`            | Real server weight                                                   |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_ULIMIT` | `0` (disabled) | Real server upper limit on connections                               |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_LLIMIT` | `0` (disabled) | Real server lower limit on connections                               |
|                                         |                |                                                                      |
| `ONEGATE_LB[0-9]_IP`                    | none           | **Mandatory**: The load balanced IP address                          |
| `ONEGATE_LB[0-9]_PORT`                  | none           | **Mandatory**: The load balanced IP port                             |
| `ONEGATE_LB[0-9]_SERVER_HOST`           | none           | Real server address (`IP or hostname`)                               |
| `ONEGATE_LB[0-9]_SERVER_PORT`           | none           | Real server port                                                     |
| `ONEGATE_LB[0-9]_SERVER_WEIGHT`         | `1`            | Real server weight                                                   |
| `ONEGATE_LB[0-9]_SERVER_ULIMIT`         | `0` (disabled) | Real server upper limit on connections                               |
| `ONEGATE_LB[0-9]_SERVER_LLIMIT`         | `0` (disabled) | Real server lower limit on connections                               |
