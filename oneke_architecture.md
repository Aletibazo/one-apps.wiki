```mermaid
graph TD
  i1["Internet" shape=ellipse style=dashed]
  v1["vnf / 1|eth0: 10.2.11.86|NAT ⇅|eth1: 172.20.0.86"]
  m1["master / 1|eth0: 172.20.0.101|GW: 172.20.0.86\nDNS: 1.1.1.1"]
  w1["worker / 1|eth0: 172.20.0.102|GW: 172.20.0.86\nDNS: 1.1.1.1"]
  s1["storage / 1|eth0: 172.20.0.103|GW: 172.20.0.86\nDNS: 1.1.1.1"]

  i1 -->|eth0| v1
  v1 -->|eth1| m1
  v1 -->|eth1| w1
  v1 -->|eth1| s1
```