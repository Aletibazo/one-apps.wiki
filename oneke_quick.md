[//]: # ( vim: set wrap : )

# Quick Start

## Non-HA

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

1. Download the `Service OneKE 1.27` (or the *airgapped* version `Service OneKE 1.27a`):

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

2. Adjust Flow and VM templates to meet you needs. (You may want to increase `CPU` and `MEMORY` for workers, add `HOT_RESIZE=[...]` or setup anti-affined VM groups, etc.)

   ```shell
   $ oneflow-template update 104
   ```
   ```shell
   $ onetemplate update 205
   ```

> [!WARNING]
> The `HOT_RESIZE=[...]` vector **cannot** be added to a running VM, it can only be pre-configured in a VM template.

3. Instantiate the Flow service:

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

## HA

> [!NOTE]
> For the highly-available setup both VIPs need to be provided.

```
Public Network
─────────────────────────────────────────┬───────────────────────────────────────────────────────────
                                         │ VIP0 / FLOATING_IP (3.27.6.5) (ep0.eth0.vr)
                       ┌ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ┐
                       │ OneKE vnf       │     │
                       │ ┌──eth0──┐ ┌──eth0──┐ │
                       │ │        │ │        │ │
                       │ │  VM-1  │ │  VM-2  │ │
                       │ │        │ │        │ │
                       │ └──eth1──┘ └──eth1──┘ │
                       │     │           │     │
                       │  10.0.0.2    10.0.0.3 │
                       │                 │     │
                       └ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ┘
                                         │ VIP1 / FLOATING_IP (10.0.0.1) (ep0.eth1.vr)
───────┬───────────┬─────────┬───────────┴──┬───────────┬─────────────┬───────────┬─────────┬────────
Private Network    │         │              │           │             │           │         │
       │           │         │              │           │             │           │         │
 ┌ ─ ─ ┼ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ┼ ─ ─ ─┐ ┌ ─ ─ ┼ ─ ─ ─ ─ ─ ┼ ─ ─ ┐ ┌ ─ ─ ┼ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ┼ ─ ─ ─┐
 │ OneKE master    │         │      │ │ OneKE worker    │     │ │ OneKE storage   │         │      │
 │     │           │         │      │ │     │           │     │ │     │           │         │      │
 │  10.0.0.4    10.0.0.5   10.0.0.6 │ │  10.0.0.7    10.0.0.8 │ │  10.0.0.9  10.0.0.10   10.0.0.11 │
 │     │           │         │      │ │     │           │     │ │     │           │         │      │
 │ ┌──eth0──┐ ┌──eth0──┐ ┌──eth0──┐ │ │ ┌──eth0──┐ ┌──eth0──┐ │ │ ┌──eth0──┐ ┌──eth0──┐ ┌──eth0──┐ │
 │ │        │ │        │ │        │ │ │ │        │ │        │ │ │ │        │ │        │ │        │ │
 │ │  VM-3  │ │  VM-4  │ │  VM-5  │ │ │ │  VM-6  │ │  VM-7  │ │ │ │  VM-8  │ │  VM-9  │ │  VM-10 │ │
 │ │        │ │        │ │        │ │ │ │        │ │        │ │ │ │        │ │        │ │        │ │
 │ └────────┘ └────────┘ └────────┘ │ │ └────────┘ └────────┘ │ │ └────────┘ └────────┘ └────────┘ │
 └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘ └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘ └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
```

1. Download the `Service OneKE 1.27` (or the *airgapped* version `Service OneKE 1.27a`):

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

2. Adjust Flow and VM templates to meet you needs. (You may want to increase `CPU` and `MEMORY` for workers, add `HOT_RESIZE=[...]` or setup anti-affined VM groups, etc.)

   ```shell
   $ oneflow-template update 104
   ```
   ```shell
   $ onetemplate update 205
   ```

> [!WARNING]
> The `HOT_RESIZE=[...]` vector **cannot** be added to a running VM, it can only be pre-configured in a VM template.

3. Instantiate the Flow service:

   ```shell
   $ cat >/tmp/OneKE-instantiate <<'EOF'
   {
       "name": "OneKE/1",
       "networks_values": [
           {"Public": {"id": "0"}},
           {"Private": {"id": "1"}}
       ],
       "custom_attrs_values": {
           "ONEAPP_VROUTER_ETH0_VIP0": "3.27.6.5",
           "ONEAPP_VROUTER_ETH1_VIP0": "10.0.0.1",

           "ONEAPP_RKE2_SUPERVISOR_EP": "",
           "ONEAPP_K8S_CONTROL_PLANE_EP": "",
           "ONEAPP_K8S_EXTRA_SANS": "localhost,127.0.0.1,k8s.yourdomain.it",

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

4. Scale Flow roles (if required):

   ```shell
   $ oneflow scale 105 vnf 2
   ```
   ```shell
   $ oneflow scale 105 master 3
   ```
   ```shell
   $ oneflow scale 105 worker 2
   ```
   ```shell
   $ oneflow scale 105 storage 3
   ```

> [!NOTE]
> Cardinality of the `storage` role is set to 0 by default to allow deployments with Longhorn disabled.

## Accessing the Cluster

Please refer to the dedicated sections in [Operating OneKE](oneke_ops).

## Deploying with Terraform

An example `HCL2` file could look like this:

```hcl
terraform {
  required_providers {
    opennebula = {
      source = "OpenNebula/opennebula"
      version = ">= 1.4.0"
    }
  }
}

variable "one" {
  type = object({
    host = string
    pswd = string
  })
}

data "http" "appliances" {
  url = "https://marketplace.opennebula.io/appliance"
  request_headers = {
    User-Agent = "OpenNebula 6.8.0"
    Accept     = "application/json"
  }
}

locals {
  appliances = {
    for a in jsondecode(data.http.appliances.response_body).appliances : a.name => a
  }

  name = "Service OneKE 1.27"

  service = local.appliances[local.name]

  roles = {
    for k, v in local.service.roles : k => merge(local.appliances[v], {
      opennebula_template = jsondecode(local.appliances[v].opennebula_template)
    })
  }

  md5_to_url = {
    for f in distinct(flatten([
      for r in values(local.roles) : concat(
        try(r.files, []),
        [for d in try(r.disks, []) : local.appliances[d].files]
      )
    ])) : f.md5 => f.url
  }

  role_to_md5 = {
    for k, v in local.roles : k => [
      for f in flatten(concat(
        try(v.files, []),
        [for d in try(v.disks, []) : local.appliances[d].files]
      )) : f.md5
    ]
  }
}

provider "opennebula" {
  endpoint      = "http://${var.one.host}:2633/RPC2"
  flow_endpoint = "http://${var.one.host}:2474"
  username      = "oneadmin"
  password      = var.one.pswd
}

resource "opennebula_image" "oneke" {
  for_each     = local.md5_to_url
  name         = "${local.name} ${each.key}"
  datastore_id = 1
  persistent   = false
  permissions  = 642
  dev_prefix   = "vd"
  driver       = "qcow2"
  path         = each.value
}

resource "opennebula_template" "oneke" {
  for_each = local.roles
  name     = "${local.name} ${each.key}"
  cpu      = try(each.value["opennebula_template"].CPU, null)
  vcpu     = try(each.value["opennebula_template"].VCPU, null)
  memory   = try(each.value["opennebula_template"].MEMORY, null)
  context  = try(each.value["opennebula_template"].CONTEXT, null)

  dynamic "graphics" {
    for_each = try([each.value["opennebula_template"].GRAPHICS], [])
    content {
      type   = try(graphics.value.TYPE, null)
      listen = try(graphics.value.LISTEN, null)
    }
  }

  dynamic "os" {
    for_each = try([each.value["opennebula_template"].OS], [])
    content {
      arch = try(os.value.ARCH, null)
      boot = "disk0"
    }
  }

  dynamic "disk" {
    for_each = local.role_to_md5[each.key]
    content {
      image_id = opennebula_image.oneke[disk.value].id
    }
  }
}

resource "opennebula_service_template" "oneke" {
  name        = local.name
  permissions = 642
  uname       = "oneadmin"
  gname       = "oneadmin"
  template = jsonencode({ "TEMPLATE" = { "BODY" = merge(
    jsondecode(local.service["opennebula_template"]),
    {
      "roles" : [
        for r in jsondecode(local.service["opennebula_template"]).roles : merge(
          r,
          { vm_template = tonumber(opennebula_template.oneke[r.name].id) }
        )
      ]
    }
  ) } })
}

resource "opennebula_service" "oneke" {
  name        = local.name
  template_id = opennebula_service_template.oneke.id
  extra_template = jsonencode({
    networks_values = [
      { Public = { id = "0" } },
      { Private = { id = "1" } },
    ]
    custom_attrs_values = {
      ONEAPP_VROUTER_ETH0_VIP0 = ""
      ONEAPP_VROUTER_ETH1_VIP0 = ""

      ONEAPP_RKE2_SUPERVISOR_EP   = "ep0.eth0.vr:9345"
      ONEAPP_K8S_CONTROL_PLANE_EP = "ep0.eth0.vr:6443"
      ONEAPP_K8S_EXTRA_SANS       = "localhost,127.0.0.1,ep0.eth0.vr,$${vnf.TEMPLATE.CONTEXT.ETH0_IP}"

      ONEAPP_K8S_MULTUS_ENABLED = "NO"
      ONEAPP_K8S_MULTUS_CONFIG  = ""

      ONEAPP_K8S_CNI_PLUGIN   = "cilium"
      ONEAPP_K8S_CNI_CONFIG   = ""
      ONEAPP_K8S_CILIUM_RANGE = ""

      ONEAPP_K8S_METALLB_ENABLED = "NO"
      ONEAPP_K8S_METALLB_CONFIG  = ""
      ONEAPP_K8S_METALLB_RANGE   = ""

      ONEAPP_K8S_LONGHORN_ENABLED = "YES"
      ONEAPP_STORAGE_DEVICE       = "/dev/vdb"
      ONEAPP_STORAGE_FILESYSTEM   = "xfs"

      ONEAPP_K8S_TRAEFIK_ENABLED      = "YES"
      ONEAPP_VNF_HAPROXY_INTERFACES   = "eth0"
      ONEAPP_VNF_HAPROXY_REFRESH_RATE = "30"
      ONEAPP_VNF_HAPROXY_LB0_PORT     = "9345"
      ONEAPP_VNF_HAPROXY_LB1_PORT     = "6443"
      ONEAPP_VNF_HAPROXY_LB2_PORT     = "443"
      ONEAPP_VNF_HAPROXY_LB3_PORT     = "80"

      ONEAPP_VNF_DNS_ENABLED         = "YES"
      ONEAPP_VNF_DNS_INTERFACES      = "eth1"
      ONEAPP_VNF_DNS_NAMESERVERS     = "1.1.1.1,8.8.8.8"
      ONEAPP_VNF_NAT4_ENABLED        = "YES"
      ONEAPP_VNF_NAT4_INTERFACES_OUT = "eth0"
      ONEAPP_VNF_ROUTER4_ENABLED     = "YES"
      ONEAPP_VNF_ROUTER4_INTERFACES  = "eth0,eth1"
    }
  })
  timeouts {
    create = "10m"
    delete = "5m"
  }
}
```

> [!NOTE]
> The script above takes care of downloading templates and images, no preliminary `oneflow export` operation is required.
