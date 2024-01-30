# OpenNebula Apps Documentation

The OpenNebula Apps project offers a comprehensive suite of tools to construct specialized appliances tailored for your OpenNebula cloud environment. Within this repository, you'll find:

* Contextualization packages designed for both Linux and Windows operating systems.
* Packer build scripts crafted to generate contextualized qcow2 disk images compatible with a variety of standard Linux OS distributions.
* The Virtual Router (VR) appliance, delivering multiple virtualized network functions (VNFs) to enhance network operations within your cloud setup.
* The OneKE appliance, streamlining the deployment of a Kubernetes platform, ensuring a more efficient and optimized experience.

## Contents

* Build Instructions
  * [Requirements](tool_reqs)
  * [Using the build tools](tool_use)
  * [Developer information](tool_dev)
* Linux Contextualization Packages
  * [Release notes](linux_release)
  * [Installation](linux_installation)
  * [Features and usage](linux_feature)
  * [Context attributes reference](linux_ref)
  * [Developer information](linux_dev)
* Windows Contextualization Packages
  * [Release notes](win_release)
  * [Installation](win_installation)
  * [Features and usage](win_feature)
  * [Context attributes reference](win_ref)
  * [Developer information](win_dev)
* [OpenNebula Apps Overview](apps_intro)
* OneKE (OpenNebula Kubernetes Edition)
  * [Release Notes](oneke_release)
  * [Overview](oneke_intro)
  * [Architecture](oneke_architecture)
  * [Kubernetes Components](oneke_components)
    * [Persistent Storage](oneke_longhorn)
    * [Ingress Controller](oneke_traefik)
    * [Load Balancing](oneke_lb)
  * [Deploying a OneKE cluster](oneke_deploy)
  * [Operating OneKE](oneke_ops)
  * [Troubleshooting](oneke_troubleshoot)
* Virtual Router
  * [Release notes](vr_release)
  * [Overview](vr_intro)
  * [Quick Start](vr_quick)
  * [OpenRC Services](vr_services)
  * [Load Balancing](vr_balancing)
  * Virtual Router Modules
    * [Keepalived: Failover](vr_keepalive)
    * [Router4](vr_router4)
    * [NAT4](vr_nat4)
    * [HAProxy Load Balancer](vr_haproxy)
    * [Keepalived: LVS Load Balancer](vr_lvs)
    * [SDNAT4](vr_sdnat4)
    * [DNS](vr_dns)
    * [DHCP4](vr_dhcp4)
  * [Glossary](vr_glossary)
* WordPress
  * [Release notes](wp_release)
  * [Overview](wp_intro)
  * [Features and usage](wp_feature)
