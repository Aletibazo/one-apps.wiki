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
  * [Release Notes](linux_release)
  * [Installation](linux_installation)
  * [Features and usage](linux_feature)
  * [Context attributes reference](linux_ref)
  * [Developer information](linux_dev)
  * [Troubleshooting and Logs](linux_log)
* Windows Contextualization Packages
  * [Release Notes](win_release)
  * [Installation](win_installation)
  * [Features and usage](win_feature)
  * [Context attributes reference](win_ref)
  * [Developer information](win_dev)
  * [Troubleshooting and Logs](win_log)
* [OpenNebula Apps Overview](apps_intro)
* [OS Appliances update policy](apps_update_policy)
* OneKE (OpenNebula Kubernetes Edition)
  * [Release Notes](oneke_release)
  * [Overview](oneke_intro)
  * [Quick Start](oneke_quick)
  * [Architecture](oneke_architecture)
  * [Kubernetes Components](oneke_components)
    * [Persistent Storage](oneke_longhorn)
    * [Ingress Controller](oneke_traefik)
    * [Load Balancing](oneke_lb)
  * [Deploying OneKE](oneke_deploy)
  * [Operating OneKE](oneke_ops)
  * [Troubleshooting](oneke_troubleshoot)
* Virtual Router
  * [Release Notes](vr_release)
  * [Overview](vr_intro)
  * [Quick Start](vr_quick)
  * [OpenRC Services](vr_services)
  * Virtual Router Modules
    * [Router4](vr_router4)
    * [NAT4](vr_nat4)
    * [SDNAT4](vr_sdnat4)
    * [Load Balancing](vr_balancing)
    * [DNS](vr_dns)
    * [DHCP4](vr_dhcp4)
    * [Keepalived: Failover](vr_keepalive)
    * [Wireguard VPN](vr_wg)
  * [Glossary](vr_glossary)
* WordPress
  * [Release Notes](wp_release)
  * [Overview](wp_intro)
  * [Features and usage](wp_feature)
* Harbor Container Registry
  * [Release Notes](harbor_release)
  * [Overview](harbor_intro)
  * [Quick Start](harbor_quick)
  * [Features and usage](harbor_feature)
* MinIO
  * [Release Notes](minio_release)
  * [Overview](minio_intro)
  * [Quick Start](minio_quick)
  * [Features and usage](minio_feature)
* Lithops
  * [Release Notes](lithops_release)
  * [Overview](lithops_intro)
  * [Quick Start](lithops_quick)
  * [Features and usage](lithops_feature)
* Development
  * [Virtual Router](vr_devel)
