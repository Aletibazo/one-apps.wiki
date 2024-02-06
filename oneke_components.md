[//]: # ( vim: set wrap : )

# Kubernetes Components

In this section we describe the components that can be activated within a OneKE cluster:
- [Persistent Storage (Longhorn)](oneke_longhorn)
- [Ingress Controller (Traefik)](oneke_traefik)
- [Load Balancing (Cilium and MetalLB)](oneke_lb)
- Cleanup Routine (One-Cleaner)

## Cleanup Routine (One-Cleaner)

`One-Cleaner` is a simple `CronJob` resource deployed by default in OneKE during cluster creation.
It is triggered every `2` minutes and its sole purpose is to remove/clean up non-existent/destroyed nodes from the cluster by comparing Kubernetes and OneGate states.
