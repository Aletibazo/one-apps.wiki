[//]: # ( vim: set wrap : )

# HAProxy Load Balancer


To define a **static** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_HAPROXY_ENABLED         = "YES",
  ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED = "NO", # Disable "dynamic" load-balancing.

  ONEAPP_VNF_HAPROXY_LB0_IP   = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_HAPROXY_LB0_PORT = "80",

  ONEGATE_VNF_HAPROXY_LB0_SERVER0_HOST = "172.20.0.104",
  ONEGATE_VNF_HAPROXY_LB0_SERVER0_PORT = "8080",
  ...
]
```

To define a **dynamic** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_HAPROXY_ENABLED         = "YES",
  ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_HAPROXY_LB0_IP   = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_HAPROXY_LB0_PORT = "80",
  ...
]
```

To dynamically add a backend, execute from inside of the backend VM:

```shell
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_PORT=80"
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_HOST=172.20.0.104"
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_PORT=8080"
```

> [!NOTE]
> The `ONEGATE_HAPROXY_LB0_IP` / `ONEGATE_HAPROXY_LB0_PORT` pair **must** match `ONEAPP_VNF_HAPROXY_LB0_IP` / `ONEAPP_VNF_HAPROXY_LB0_PORT`, otherwise HAProxy will **not** be dynamically reconfigured.

> [!NOTE]
> Backend VMs **must** have the `CONTEXT = [ ..., BACKEND = "YES", ... ]` setting defined, otherwise HAProxy will **not** be reconfigured.

> [!NOTE]
> Both VR and backends **must** be attached to the same VNET, either **directly** or **nested** via a [`reservation`](https://docs.opennebula.io/stable/management_and_operations/network_management/self_provision.html#reservations).

> [!NOTE]
> You can define backends statically and dynamically at the same time, they will be merged together.

## Context Configuration Attributes

| Parameter                                     | Default  | Description                                                      |
|:----------------------------------------------|:---------|:-----------------------------------------------------------------|
| `ONEAPP_VNF_HAPROXY_ENABLED`                  | `NO`     | Enable/Disable HAProxy feature (`YES/NO`)                        |
| `ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED`          | `NO`     | Enable/Disable dynamic backends via OneGate (`YES/NO`)           |
| `ONEAPP_VNF_HAPROXY_INTERFACES`               | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                      |
| `ONEAPP_VNF_HAPROXY_REFRESH_RATE`             | `30`     | Refresh rate between updates of the pool of backends (`seconds`) |
|                                               |          |                                                                  |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_IP`               | none     | **Mandatory**: Load balanced IP address                          |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_PORT`             | none     | **Mandatory**: IP port to specify connection                     |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_SERVER[0-9]_HOST` | none     | Backend address (`IP or hostname`)                               |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_SERVER[0-9]_PORT` | none     | Backend port                                                     |
|                                               |          |                                                                  |
| `ONEGATE_HAPROXY_LB[0-9]_IP`                  | none     | **Mandatory**: The load balanced IP address                      |
| `ONEGATE_HAPROXY_LB[0-9]_PORT`                | none     | **Mandatory**: The load balanced IP port                         |
| `ONEGATE_HAPROXY_LB[0-9]_SERVER_HOST`         | none     | Backend address (`IP or hostname`)                               |
| `ONEGATE_HAPROXY_LB[0-9]_SERVER_PORT`         | none     | Backend port                                                     |
