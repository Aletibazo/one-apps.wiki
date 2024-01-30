[//]: # ( vim: set wrap : )

# DNS

This feature implements a DNS recursor, the main use case of it would be to provide DNS to VMs running inside an isolated (no Internet access), **private** VNET.

For example to enable the recursor on a `172.20.0.0/24` VNET:

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH1_VIP0 = "172.20.0.123",
  ...
  ONEAPP_VNF_DNS_ENABLED         = "YES",
  ONEAPP_VNF_DNS_INTERFACES      = "eth1",
  ONEAPP_VNF_DNS_MAX_CACHE_TTL   = "",
  ONEAPP_VNF_DNS_USE_ROOTSERVERS = "YES",
  ...
]
```

The `172.20.0.0/24` VNET **should** have `DNS` parameter set to `172.20.0.123` (VIP).

```shell
$ onevnet show private -j | jq -r .VNET.TEMPLATE.DNS
172.20.0.123
```

The backend VM **should** inherit the DNS setting:

```dosini
CONTEXT = [
  ...
  ETH0_DNS = "172.20.0.123",
  ...
]
```

## Context Configuration Attributes

| Parameter                         | Default  | Description                                                                      |
|:----------------------------------|:---------|:---------------------------------------------------------------------------------|
| `ONEAPP_VNF_DNS_ENABLED`          | `NO`     | Enable/Disable DNS feature (`YES/NO`)                                            |
| `ONEAPP_VNF_DNS_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                                      |
| `ONEAPP_VNF_DNS_MAX_CACHE_TTL`    | `3600`   | Maximum caching time (`seconds`)                                                 |
| `ONEAPP_VNF_DNS_USE_ROOTSERVERS`  | `YES`    | Use root name servers directly (`YES/NO`)                                        |
| `ONEAPP_VNF_DNS_NAMESERVERS`      | none     | List of upstream NSs to forward queries to (`<IP>[@<PORT>] ...`)                 |
| `ONEAPP_VNF_DNS_UPSTREAM_TIMEOUT` | `1128`   | Upstream NS connection timeout (`milliseconds`)                                  |
| `ONEAPP_VNF_DNS_ALLOWED_NETWORKS` | all SNs  | Client networks from which is allowed to make queries (`<network>/<prefix> ...`) |
| `ONEAPP_VNF_DNS_TCP_DISABLED`     | `NO`     | Enable/Disable service over TCP (`YES/NO`)                                       |
| `ONEAPP_VNF_DNS_UDP_DISABLED`     | `NO`     | Enable/Disable service over UDP (`YES/NO`)                                       |
| `ONEAPP_VNF_DNS_CLUSTER_DOMAIN`   | `vr`     | Expose `ipX.ethY.vr`, `vipX.ethY.vr` and `epX.ethY.vr` DNS **local-zone** names  |

## IP / VIP / EP Local-Zone Domain Names

Similarly to [IP / VIP / EP Placeholders](vr_balancing#ip--vip--ep-placeholders) same logic is reused by the DNS feature. When `ONEAPP_VNF_DNS_CLUSTER_DOMAIN` context variable is non-empty, then the recursor (unbound) exposes `ipX.ethY.<ONEAPP_VNF_DNS_CLUSTER_DOMAIN>`, `vipX.ethY.<ONEAPP_VNF_DNS_CLUSTER_DOMAIN>`, `epX.ethY.<ONEAPP_VNF_DNS_CLUSTER_DOMAIN>` domain names, so they can be accessed from VNETs attached to the VR.

The primary use case for these domain names would be to always have identical endpoints regardless of the underlying VNETs / subnets / IP addresses. So for example an internal VM could access a service behind TCP LB via `https://ep0.eth0.vr`. This especially makes a lot of sense for OneFlow services which can be instantiated multiple times requiring minimal configuration.

<table>
  <tr><th colspan="2">CONTEXT VARIABLES</th>
      <th colspan="3">LOCAL-ZONE DOMAINS</th></tr>

  <tr><th>ETH0_IP</th>
      <th>ONEAPP_VROUTER_ETH0_VIP0</th>      <th>ip0.eth0.vr</th>
      <th>vip0.eth0.vr</th>
      <th>ep0.eth0.vr</th></tr>

  <tr><td><code>10.11.12.13/24</code></td>
      <td><code>10.11.12.254/24</code></td>
      <td><code>10.11.12.13</code></td>
      <td><code>10.11.12.254</code></td>
      <td><code>10.11.12.254</code></td></tr>

  <tr><td><code>10.11.12.13/24</code></td>
      <td>undefined</td>
      <td><code>10.11.12.13</code></td>
      <td>undefined</td>
      <td><code>10.11.12.13</code></td></tr>

  <tr><td>undefined</td>
      <td><code>10.11.12.254/24</code></td>
      <td>undefined</td>
      <td><code>10.11.12.254</code></td>
      <td><code>10.11.12.254</code></td></tr>

  <tr><td>undefined</td>
      <td>undefined</td>
      <td>undefined</td>
      <td>undefined</td>
      <td>undefined</td></tr>
</table>
