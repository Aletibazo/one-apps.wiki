# Kubernetes Components

In this section we describe the components that can be installed within a OneKE cluster can:
- Persistence (Longhorn)
- Ingress Controller (Traefik)
- Load Balancing (Cilium)
- Load Balancing (MetalLB)
- Cleanup Routine (One-Cleaner)

## Persistence (Longhorn)

Longhorn is deployed during the cluster creation from an official Helm chart with the following manifest:

```yaml
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: longhorn-system
    ---
    apiVersion: helm.cattle.io/v1
    kind: HelmChart
    metadata:
      name: one-longhorn
      namespace: kube-system
    spec:
      targetNamespace: longhorn-system
      chartContent: <BASE64 OF A LONGHORN HELM CHART TGZ FILE>
      valuesContent: |
        defaultSettings:
          createDefaultDiskLabeledNodes: true
          taintToleration: "node.longhorn.io/create-default-disk=true:NoSchedule"
        longhornManager:
          tolerations:
            - key: node.longhorn.io/create-default-disk
              value: "true"
              operator: Equal
              effect: NoSchedule
        longhornDriver:
          tolerations:
            - key: node.longhorn.io/create-default-disk
              value: "true"
              operator: Equal
              effect: NoSchedule
          nodeSelector:
            node.longhorn.io/create-default-disk: "true"
        longhornUI:
          tolerations:
            - key: node.longhorn.io/create-default-disk
              value: "true"
              operator: Equal
              effect: NoSchedule
          nodeSelector:
            node.longhorn.io/create-default-disk: "true"
    ---
    kind: StorageClass
    apiVersion: storage.k8s.io/v1
    metadata:
      name: longhorn-retain
    provisioner: driver.longhorn.io
    allowVolumeExpansion: true
    reclaimPolicy: Retain
    volumeBindingMode: Immediate
    parameters:
      fsType: "ext4"
      numberOfReplicas: "3"
      staleReplicaTimeout: "2880"
      fromBackup: ""
```

- A dedicated namespace ``longhorn-system`` is provided.
- Tolerations and nodeSelectors are applied to specific components of the Longhorn cluster \
  to prevent storage nodes from handling regular workloads.
- Additional storage class is provided.

> [!IMPORTANT]  
> To deploy Longhorn:
>  - Set ``ONEAPP_K8S_LONGHORN_ENABLED`` to "YES".
>  - Scale up the ``storage`` role to at least a single VM (or modify the ``Service OneKE 1.27`` template before instantiating).

## Ingress Controller (Traefik)

Traefik is deployed during the cluster creation from an official Helm chart with the following manifest:

```yaml
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: traefik-system
    ---
    apiVersion: helm.cattle.io/v1
    kind: HelmChart
    metadata:
      name: one-traefik
      namespace: kube-system
    spec:
      targetNamespace: traefik-system
      chartContent: <BASE64 OF A TRAEFIK HELM CHART TGZ FILE>
      valuesContent: |
        deployment:
          replicas: 2
        affinity:
          podAntiAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              - topologyKey: kubernetes.io/hostname
                labelSelector:
                  matchLabels:
                    app.kubernetes.io/name: traefik
        service:
          type: NodePort
        ports:
          web:
            nodePort: 32080
          websecure:
            nodePort: 32443
```

- A dedicated namespace ``traefik-system`` is provided.
- An [anti-affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) rule is applied to Traefik pods to minmize potential downtime during failures and upgrades.
- Traefik is exposed on a ``NodePort`` type of the [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service). By default HAProxy instance (running on the leader VNF node) connects to all worker nodes to ports ``32080`` and ``32443``, then forwards all traffic coming to HAProxy to ports ``80`` and ``443``, to the Traefik instance (running inside Kubernetes).

```mermaid
graph LR;
    internet --- vnf;
    vnf --- master & worker & storage;
    internet((Internet));
    style vnf text-align:left
    style master text-align:left
    style worker text-align:left
    style storage text-align:left
    vnf[["vnf (NAT 🔀)"<br>haproxy - *:80,443<br><hr>eth0:10.2.11.86<br><hr>eth1:172.20.0.68]];
    master[master<br><hr>eth0:172.20.0.101<br><hr>GW:172.20.0.86<br>DNS:1.1.1.1];
    worker[worker<br>traefik - *:32080,32443<br><hr>eth0:172.20.0.102<br><hr>GW:172.20.0.86<br>DNS:1.1.1.1];
    storage[storage<br><hr>eth0:172.20.0.103<br><hr>GW:172.20.0.86<br>DNS:1.1.1.1];
```

> [!IMPORTANT]  
> To deploy Traefik:
> - Set ``ONEAPP_K8S_TRAEFIK_ENABLED`` to "YES".

## Load Balancing (Cilium)

When ``ONEAPP_K8S_CNI_PLUGIN`` is set to "cilium" and ``ONEAPP_K8S_CILIUM_RANGE`` is specified (for example "172.20.0.240/28"),
then OneKE should be capable of deploying LoadBalancer services (without MetalLB). More information on how to use BGP load-balancers
in Cilium can be found in the [official documentation](https://docs.cilium.io/en/stable/network/lb-ipam).

## Load Balancing (MetalLB)

```yaml
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: metallb-system
    ---
    apiVersion: helm.cattle.io/v1
    kind: HelmChart
    metadata:
      name: one-metallb
      namespace: kube-system
    spec:
      targetNamespace: metallb-system
      chartContent: <BASE64 OF A METALLB HELM CHART TGZ FILE>
      valuesContent: |
        controller:
          image:
            pullPolicy: IfNotPresent
        speaker:
          image:
            pullPolicy: IfNotPresent
```

- A dedicated namespace ``metallb-system`` is provided.
- [Image Pull Policy](https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy) is optimized for airgapped deployments.
- Precreated CRD configuration objects are provided (managed by RKE2 with [Helm Integration](https://docs.rke2.io/helm/#automatically-deploying-manifests-and-helm-charts) installed in ``/var/lib/rancher/rke2/server/manifests/one-metallb-config.yaml``). Please refer to the official documentation on [MetalLB's configuration](https://metallb.universe.tf/configuration) to learn what the use cases of MetalLB are.

> [!IMPORTANT]  
>  To deploy MetalLB:
>  - Set ``ONEAPP_K8S_METALLB_ENABLED`` to "YES".

> [!WARNING]  
> MetalLB is not suitable for use in AWS Edge Clusters, this is because AWS VPC is API-oriented and doesn't fully support networking protocols like ARP or BGP in a standard way. Please refer to the [MetalLB's Cloud Compatibility](https://metallb.universe.tf/installation/clouds) document for more info.

## Cleanup Routine (One-Cleaner)

``One-Cleaner`` is a simple ``CronJob`` resource deployed by default in OneKE during cluster creation.
It is triggered every ``2`` minutes and its sole purpose is to remove/clean up non-existent/destroyed nodes from the cluster by comparing Kubernetes and OneGate states.