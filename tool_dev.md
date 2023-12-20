# Developer Information

## Repository Structure

```
    .
    ├── appliances          # src for "service appliances"
    │   ├── lib             # WordPress, VNF and OneKE
    │   ├── OneKE
    │   ...
    │
    ├── build               # default target directory with built images
    │
    ├── context-linux       # src for linux context pacakges
    │
    ├── context-windows     # src for windows context pacakges
    │
    ├── Makefile            # triggers build process
    ├── Makefile.config     # configuration variables for Makefile
    │
    └── packer              # Packer build scripts for each distribution
        ├── postprocess.sh  # postprocessing script used in all distros
        ├── alma
        ├── alpine
        ...
        └── ubuntu
```


Certainly! Here's a refined version of the text:

Appliances are constructed using [Packer.io](https://www.packer.io/) templates, each tailored to accommodate the unique characteristics of various distributions. Within the [packer directory](https://github.com/OpenNebula/one-apps/tree/master/packer), individual folders for each distribution contain:

* A Packer template file
* Customization scripts (*.sh files)
* cloud-init.yaml user data (if required)

For multiple versions of the same distribution, like [Debian 10, 11, and 12](https://github.com/OpenNebula/one-apps/blob/master/packer/debian/debian.pkr.hcl), a shared Packer template is used, with the version passed to Packer as a parameter.

Whenever feasible, distributions with 'cloud' images serve as the starting point, launched via cloud-init within the Packer [Qemu Builder](https://developer.hashicorp.com/packer/integrations/hashicorp/qemu/latest/components/builder/qemu). In cases where 'cloud' images aren't available, the default image is used, and an installer is executed.

Primarily, this stage focuses on installing 'one-context' packages, alongside package updates and the removal of redundant elements.

Subsequently, [post-processing](https://github.com/OpenNebula/one-apps/blob/master/packer/postprocess.sh) takes place within Packer, involving the utilization of [virt-sysprep](https://www.libguestfs.org/virt-sysprep.1.html) and [virt-sparsify](https://www.libguestfs.org/virt-sparsify.1.html).

Lastly, the image undergoes compression using `qemu-img convert -c`. While image compression can be a Packer option, a separate final compression step often yields smaller image sizes.




















## Appliance Build Process

Appliances are built using the [Packer.io](https://www.packer.io/) from the templates. Due to the number of differences each distribution has its own Packer template located in [packer directory](https://github.com/OpenNebula/one-apps/tree/master/packer). In each folder you will find:
* Packer template file
* Customization scripts (*.sh files)
* cloud-init.yaml userdata (if needed)

Different versions of the same distribution (e.g. [Debian 10, 11 and 12](https://github.com/OpenNebula/one-apps/blob/master/packer/debian/debian.pkr.hcl))
share the same Packer template and the version is passed to Packer via parameter.

Should the distribution have some kind of "cloud" image we aim to use it as an entry point and boot it (using cloud-init)
in Packer [Qemu Builder](https://developer.hashicorp.com/packer/integrations/hashicorp/qemu/latest/components/builder/qemu).
For distribution that lacks "cloud" images, we use the default one and run the installer.

The main step in this stage is to install one-context packages, apart from that we also try to update the packages and remove
potentially unnecessary things.

Next step is [post-processing](https://github.com/OpenNebula/one-apps/blob/master/packer/postprocess.sh) in Packer in which we run
[virt-sysprep](https://www.libguestfs.org/virt-sysprep.1.html) and [virt-sparsify](https://www.libguestfs.org/virt-sparsify.1.html).

As a last step the image is compressed using the `qemu-img convert -c` (although image compression is an option for Packer itself,
it turned out that adding this as a last separate step producess smaller images).








    └── packer              # for each distro:
        ├── alma            #   - packer template
        ├── alpine          #   - customization scripts (*.sh)
        ...                 #   - cloud-init.yaml userdata (if needed)
        └── ubuntu          #   + postprocessing script for all

