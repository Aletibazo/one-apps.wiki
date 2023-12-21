Here's the text translated into Markdown:

---

# Architecture Overview

OneKE is available as a Virtual Appliance from the [OpenNebula Public MarketPlace](https://marketplace.opennebula.io/appliance).

Let's take a closer look at the **OneKE 1.27** MarketPlace app:

```bash
$ onemarketapp list -f NAME~'OneKE 1.27' -l NAME --no-header
OneKE 1.27 Storage
OneKE 1.27 OS disk
Service OneKE 1.27
OneKE 1.27
OneKE 1.27 VNF
OneKE 1.27 Storage disk
```

A specific version of OneKE consists of:

- A single OneFlow template `Service OneKE ..` used to instantiate a cluster.
- VM templates `OneKE .. VNF`, `OneKE ..`, `OneKE .. Storage` used to instantiate VMs.
- Disk images `OneKE .. OS disk`, `OneKE .. Storage disk` (all Kubernetes nodes are cloned from the `OneKE .. OS disk` image).

> :green_book: **Note:** A service template links to VM templates which link to disk images, in such a way that everything is recursively downloaded when importing the Virtual Appliance in the OpenNebula Cloud.

---

This text provides an overview of the OneKE architecture and its components available through the OneKE 1.27 MarketPlace app.