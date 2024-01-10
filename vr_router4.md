[//]: # ( vim: set wrap : )

# Router4

This feature selectively controls IP forwarding via `sysctl`.

For exaxmple, when three NICs (`eth0`, `eth1`, `eth2`) are attached to a VR:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_ROUTER4_ENABLED    = "YES",
  ONEAPP_VNF_ROUTER4_INTERFACES = "eth0 eth1", # same as "!eth2"
  ...
]
```

Gives:

```shell
$ cat /etc/sysctl.d/98-Router4.conf
net.ipv4.ip_forward = 0
net.ipv4.conf.all.forwarding = 0
net.ipv4.conf.default.forwarding = 0
net.ipv4.conf.eth0.forwarding = 1
net.ipv4.conf.eth1.forwarding = 1
net.ipv4.conf.eth2.forwarding = 0
```
## Module Context Configuration Attributes 

| Parameter                       | Default  | Description                              |
| :---                            | :---     | :---                                     |
| `ONEAPP_VNF_ROUTER4_ENABLED`    | `YES`    | Enable/Disable Router feature (`YES/NO`) |
| `ONEAPP_VNF_ROUTER4_INTERFACES` | all NICs | List of routed NICs (`<[!]ethX> ...`)    |
