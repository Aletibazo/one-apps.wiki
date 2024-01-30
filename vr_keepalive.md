[//]: # ( vim: set wrap : )

# Keepalived: Virtual Router Failover

VRRP in Keepalived requires a stable network (preferably private), at least one network interface (NIC) and at least one `virtual_router_id` to operate. You can create 0, 1 or multiple `Service Virtual Router` instances, they are all attached to exactly the same VNETs and have exactly the same VM template contents (including the `CONTEXT` section).

> [!NOTE]
> If you want to update multiple, existing VR instances, you have to do it one-by-one.

Upon instantiation OpenNebula (in addition to VM template contents) injects additional context variables, see below:

- `VROUTER_ID` just the id in OpenNebula's database to identify the VR.
- `VROUTER_KEEPALIVED_ID` it's the corresponding `virtual_router_id` used by VRRP.
- `ETHx_VROUTER_IP` a "floating IP" attached (if requested) to a specific NIC.

> [!NOTE]
>  The "floating IP" can be attached by adding `FLOATING_IP = "YES"` to a NIC section inside the VR instance template (`NIC = [ ..., FLOATING_IP = "YES", ... ]`).

> [!NOTE]
> Since OpenNebula 6.8.2+ there is a related feature "floating only", i.e. `FLOATING_ONLY = "YES"` attached to a NIC section (`NIC = [ ..., FLOATING_ONLY = "YES", ... ]`). When enabled, VR gets the VIP, but no other IP addresses are taken from the AR (this is ideal for **public** VNETs).

> [!IMPORTANT]
> When the `ONEAPP_VNF_KEEPALIVED_VRID` parameter is undefined, then VR tries to detect if `SERVICE_ID` is defined (or queries OneGate for that id). If it's possible to obtain the `SERVICE_ID`, then VR assumes it's running inside an OneFlow service and computes `ONEAPP_VNF_KEEPALIVED_VRID = SERVICE_ID % 255 + 1`. That way it should be relatively safe to leave `ONEAPP_VNF_KEEPALIVED_VRID` unconfigured.

## Context Attributes

### Module Configuration Attributes

| Parameter                             | Default                        | Description                                         |
|---------------------------------------|--------------------------------|-----------------------------------------------------|
| `ONEAPP_VROUTER_ETHx_VIP0`            | ETHx_VROUTER_IP                | Primary VIP for ethX                                | 
| `ONEAPP_VROUTER_ETHx_VIP<1-9>`        | none                           | Optional VIPs for ethX                              |
| `ONEAPP_VNF_KEEPALIVED_INTERFACES`    | all NICs                       | List of managed NICs (`<[!]ethX> ...`)              |
| `ONEAPP_VNF_KEEPALIVED_PASSWORD`      | VROUTER_KEEPALIVED_PASSWORD    | Global VR password (`max 8 characters`)             |
| `ONEAPP_VNF_KEEPALIVED_PRIORITY`      | `100`                          | Global VR numerical priority                        |
| `ONEAPP_VNF_KEEPALIVED_VRID`          | VROUTER_KEEPALIVED_ID          | ID used as **virtual_router_id** (`1-255`)          |
| `ONEAPP_VNF_KEEPALIVED_INTERVAL`      | `1`                            | Global advertising interval (`seconds`)             |
| `ONEAPP_VNF_KEEPALIVED_ETHx_PASSWORD` | ONEAPP_VNF_KEEPALIVED_PASSWORD | VR password for ethX (`max 8 characters`)           |
| `ONEAPP_VNF_KEEPALIVED_ETHx_PRIORITY` | ONEAPP_VNF_KEEPALIVED_PRIORITY | VR numerical priority for ethX                      |
| `ONEAPP_VNF_KEEPALIVED_ETHx_VRID`     | ONEAPP_VNF_KEEPALIVED_VRID     | ID used as **virtual_router_id** for ethX (`1-255`) |
| `ONEAPP_VNF_KEEPALIVED_ETHx_SKIP`     | `NO`                           | Exclude `ETHx` from VRRP traffic                    |
| `ONEAPP_VNF_KEEPALIVED_ETHx_INTERVAL` | ONEAPP_VNF_KEEPALIVED_INTERVAL | Advertising interval for ethX (`seconds`)           |

### OpenNebula Attributes

These attributes are automatically set by OpenNebula from the Virtual Network allocation for each NIC and the Virtual Router template.

| Parameter                             | Description                                         |
|---------------------------------------|-----------------------------------------------------|
| `VROUTER_ID`                          | VR ID in OpenNebula database                        |
| `VROUTER_KEEPALIVED_ID`               | ID used as **virtual_router_id** (`1-255`)          |
| `VROUTER_KEEPALIVED_PASSWORD`         | Global VR password (`max 8 characters`)             |
| `ETHx_VROUTER_IP`                     | VIP for ethX                                        |
| `ETHx_VROUTER_MANAGEMENT`             | Set ethX a management interface (`YES/NO`)          |

