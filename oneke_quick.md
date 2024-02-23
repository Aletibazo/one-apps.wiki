[//]: # ( vim: set wrap : )

# Quick Start

In this section we focus on a quick deployment of OneKE using CLI commands. For Sunstone UI guide (with screenshots) please refer to the [Running Kubernetes Clusters](https://docs.opennebula.io/stable/quick_start/usage_basics/running_kubernetes_clusters.html) quick-start document.

> [!NOTE]
> The simplest configuration doesn't require any VIP definitions.

```
Public Network
─────────────────────────────┬────────────────────────────────────
                             │ PUBLIC_IP (3.27.6.5) (ep0.eth0.vr)
                     ┌ ─ ─ ─ ┼ ─ ─ ─ ┐
                     │  OneKE vnf    │
                     │       │       │
                     │  ┌──eth0──┐   │
                     │  │        │   │
                     │  │  VM-1  │   │
                     │  │        │   │
                     │  └──eth1──┘   │
                     │       │       │
                     │    10.0.0.1   │
                     │ (ep0.eth1.vr) │
                     │       │       │
                     └ ─ ─ ─ ┼ ─ ─ ─ ┘
                             │
─────────┬───────────────────┼───────────────────┬────────────────
Private Network              │                   │
         │                   │                   │
 ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐  ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐  ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐
 │  OneKE master  │  │  OneKE worker  │  │ OneKE storage  │
 │       │        │  │       │        │  │       │        │
 │    10.0.0.2    │  │    10.0.0.3    │  │    10.0.0.4    │
 │       │        │  │       │        │  │       │        │
 │   ┌──eth0──┐   │  │   ┌──eth0──┐   │  │   ┌──eth0──┐   │
 │   │        │   │  │   │        │   │  │   │        │   │
 │   │  VM-2  │   │  │   │  VM-3  │   │  │   │  VM-4  │   │
 │   │        │   │  │   │        │   │  │   │        │   │
 │   └────────┘   │  │   └────────┘   │  │   └────────┘   │
 └ ─ ─ ─ ─ ─ ─ ─ ─┘  └ ─ ─ ─ ─ ─ ─ ─ ─┘  └ ─ ─ ─ ─ ─ ─ ─ ─┘
```

1. Download the `Service OneKE 1.27` from the OpenNebula Marketplace:

   ```shell
   $ onemarketapp export 'Service OneKE 1.27' 'Service OneKE 1.27' --datastore 1
   IMAGE
       ID: 202
       ID: 203
       ID: 204
   VMTEMPLATE
       ID: 204
       ID: 205
       ID: 206
   SERVICE_TEMPLATE
       ID: 104
   ```

> [!NOTE]
> IDs are automatically assigned and their actual values depend on the state of the OpenNebula cluster at hand.

> [!IMPORTANT]
> You can also use the `Service OneKE 1.27 Airgapped`, the airgapped version that includes all the docker images required for initial deployment (without the Internet connection).

2. [*Optional*] Adjust Flow and VM templates to meet you needs. (You may want to increase `CPU` and `MEMORY` for workers, add `HOT_RESIZE=[...]` or setup anti-affined VM groups, etc...)

   ```shell
   $ oneflow-template update 104
   ```
   ```shell
   $ onetemplate update 205
   ```

> [!WARNING]
> The `HOT_RESIZE=[...]` vector **cannot** be added to a running VM, it can only be pre-configured in a VM template.

3. Instantiate the Flow service. You need to select the OpenNebula Virtual Networks that will be used as Public/Private (in the example below VNETs 0 and 1, please adjust to your installation), and the components you want to enable for your k8s cluster:

   ```shell
   $ cat >/tmp/OneKE-instantiate <<'EOF'
   {
       "name": "OneKE/1",
       "networks_values": [
           {"Public": {"id": "0"}},
           {"Private": {"id": "1"}}
       ],
       "custom_attrs_values": {
           "ONEAPP_VROUTER_ETH0_VIP0": "",
           "ONEAPP_VROUTER_ETH1_VIP0": "",

           "ONEAPP_RKE2_SUPERVISOR_EP": "ep0.eth0.vr:9345",
           "ONEAPP_K8S_CONTROL_PLANE_EP": "ep0.eth0.vr:6443",
           "ONEAPP_K8S_EXTRA_SANS": "localhost,127.0.0.1,ep0.eth0.vr,${vnf.TEMPLATE.CONTEXT.ETH0_IP},k8s.yourdomain.it",

           "ONEAPP_K8S_MULTUS_ENABLED": "NO",
           "ONEAPP_K8S_MULTUS_CONFIG": "",
           "ONEAPP_K8S_CNI_PLUGIN": "cilium",
           "ONEAPP_K8S_CNI_CONFIG": "",
           "ONEAPP_K8S_CILIUM_RANGE": "",

           "ONEAPP_K8S_METALLB_ENABLED": "NO",
           "ONEAPP_K8S_METALLB_CONFIG": "",
           "ONEAPP_K8S_METALLB_RANGE": "",

           "ONEAPP_K8S_LONGHORN_ENABLED": "YES",
           "ONEAPP_STORAGE_DEVICE": "/dev/vdb",
           "ONEAPP_STORAGE_FILESYSTEM": "xfs",

           "ONEAPP_K8S_TRAEFIK_ENABLED": "YES",
           "ONEAPP_VNF_HAPROXY_INTERFACES": "eth0",
           "ONEAPP_VNF_HAPROXY_REFRESH_RATE": "30",
           "ONEAPP_VNF_HAPROXY_LB0_PORT": "9345",
           "ONEAPP_VNF_HAPROXY_LB1_PORT": "6443",
           "ONEAPP_VNF_HAPROXY_LB2_PORT": "443",
           "ONEAPP_VNF_HAPROXY_LB3_PORT": "80",

           "ONEAPP_VNF_DNS_ENABLED": "YES",
           "ONEAPP_VNF_DNS_INTERFACES": "eth1",
           "ONEAPP_VNF_DNS_NAMESERVERS": "1.1.1.1,8.8.8.8",
           "ONEAPP_VNF_NAT4_ENABLED": "YES",
           "ONEAPP_VNF_NAT4_INTERFACES_OUT": "eth0",
           "ONEAPP_VNF_ROUTER4_ENABLED": "YES",
           "ONEAPP_VNF_ROUTER4_INTERFACES": "eth0,eth1"
       }
   }
   EOF
   $ oneflow-template instantiate 'Service OneKE 1.27' /tmp/OneKE-instantiate
   ID: 105
   ```

   After successful deployment the Flow service should be in the `RUNNING` state:

   ```shell
   $ oneflow list
     ID USER     GROUP    NAME                           STARTTIME STAT
    105 oneadmin oneadmin Service OneKE 1.27        02/15 09:46:56 RUNNING
   ```
   and all VMs are also in RUNNING state

   ```shell
   $ onevm list -f NAME~'service_105' -l NAME,STAT
   NAME                    ... STAT
   storage_0_(service_105) ... runn
   worker_0_(service_105)  ... runn
   master_0_(service_105)  ... runn
   vnf_0_(service_105)     ... runn
   ```

## Accessing the Cluster

Please refer to the dedicated sections in [Operating OneKE](oneke_ops).
