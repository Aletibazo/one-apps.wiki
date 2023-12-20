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

## Appliance Build Process

Appliances are constructed using [Packer.io](https://www.packer.io/) templates, each tailored to accommodate the unique characteristics of various distributions. Within the [packer directory](https://github.com/OpenNebula/one-apps/tree/master/packer), individual folders for each distribution contain:

* A Packer template file
* Customization scripts (*.sh files)
* cloud-init.yaml user data (if required)

For multiple versions of the same distribution, like [Debian 10, 11, and 12](https://github.com/OpenNebula/one-apps/blob/master/packer/debian/debian.pkr.hcl), a shared Packer template is used, with the version passed to Packer as a parameter.

Whenever feasible, distributions with 'cloud' images serve as the starting point, launched via cloud-init within the Packer [Qemu Builder](https://developer.hashicorp.com/packer/integrations/hashicorp/qemu/latest/components/builder/qemu). In cases where 'cloud' images aren't available, the default image is used, and an installer is executed.

Primarily, this stage focuses on installing 'one-context' packages, alongside package updates and the removal of redundant elements.

Subsequently, [post-processing](https://github.com/OpenNebula/one-apps/blob/master/packer/postprocess.sh) takes place within Packer, involving the utilization of [virt-sysprep](https://www.libguestfs.org/virt-sysprep.1.html) and [virt-sparsify](https://www.libguestfs.org/virt-sparsify.1.html).

Lastly, the image undergoes compression using `qemu-img convert -c`. While image compression can be a Packer option, a separate final compression step often yields smaller image sizes.








    └── packer              # for each distro:
        ├── alma            #   - packer template
        ├── alpine          #   - customization scripts (*.sh)
        ...                 #   - cloud-init.yaml userdata (if needed)
        └── ubuntu          #   + postprocessing script for all

