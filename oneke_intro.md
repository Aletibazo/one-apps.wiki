[//]: # ( vim: set wrap : )

# Overview

OneKE is a minimal [hyperconverged](https://en.wikipedia.org/wiki/Hyper-converged_infrastructure) Kubernetes platform that comes with OpenNebula out of the box. OneKE is based on [RKE2 - Rancher's Next Generation Kubernetes Distribution](https://docs.rke2.io/) with preinstalled components to handle persistence, ingress traffic, and on-prem load balancing.

## Download

The latest version of OneKE can be downloaded from the OpenNebula public Marketplace:

* [Service OneKE 1.27](https://marketplace.opennebula.io/appliance/7c82d610-73f1-47d1-a85a-d799e00c631e)
* [Service OneKE 1.27 Airgapped](https://marketplace.opennebula.io/appliance/6f97fe15-0d4f-4a13-9cec-1766cd2bf225)

## Components

| Component                   | Version                                                                   |
|-----------------------------|---------------------------------------------------------------------------|
| Ubuntu                      | 22.04 LTS                                                                 |
| Kubernetes/RKE2             | v1.27.2+rke2r1                                                            |
| CNI/RKE2                    | v1.27.2+rke2r1                                                            |
| Longhorn                    | 1.4.1                                                                     |
| MetalLB                     | 0.13.9                                                                    |
| Traefik                     | 2.10.0                                                                    |
| Contextualization package   | 6.6.1                                                                     |

## Requirements

* OpenNebula version: >= 6.4
* [OneFlow](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/overview.html) and [OneGate](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/onegate_usage.html) for multi-node orchestration.
* Recommended Memory per VM: 512 MB (**vnf**), 3 GB (**master**), 3 GB (**worker**), 3 GB (**storage**).
* Minimal Cores (VCPU) per VM: 1 (**vnf**), 2 (**master**), 2 (**worker**), 2 (**storage**).
