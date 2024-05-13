[//]: # ( vim: set wrap : )

# Persistent Storage: Longhorn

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

- A dedicated namespace `longhorn-system` is provided.
- Tolerations and nodeSelectors are applied to specific components of the Longhorn cluster to prevent storage nodes from handling regular workloads.
- Additional storage class is provided.

> [!IMPORTANT]
> To deploy Longhorn:
>  - Set `ONEAPP_K8S_LONGHORN_ENABLED` to "YES".
>  - In order to avoid split-brain situations, Longhorn expect at least three storage nodes. Scale up the `storage` role cardinality to **at least three VMs** (or modify the `Service OneKE 1.27` template before instantiating).


## Accessing the Longhorn Web UI
You will be able to manage Longhorn thorugh its Web UI. Longhorn will create a ClusterIP Kubernetes service indicating its IP address and port. Check it with the following command:
```
kubectl -n longhorn-system get svc | grep longhorn-frontend
```

You will be able to reach the Web UI from any of the cluster nodes. You can use a SOCKs proxy (i.e. the SSH SOCKS proxy functionality) to open the Web UI in a web browser. Alternatively, if Traefik is enabled in the cluster, you can expose the Longhorn service through the external VNF IP by creating an IngressRoute object. 
