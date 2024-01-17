# Load Balancing

OneKE includes to load balancing componentes:
  - Cilium
  - MetalLB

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