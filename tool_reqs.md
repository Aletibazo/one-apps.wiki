# Requirements

## Build system

Any Linux distribution can be used to build the contextualization packages and appliances. However it is probably easier to meet the dependencies below either with a deb based system (e.g. Debian or Ubuntu) or with Fedora.

## Software Dependencies  

### Linux Context Packages
* Ruby
* fpm Ruby gem. Use `gem install`
* dpkg
* rpm

### Windows Context Packages
* latest [msitools](https://wiki.gnome.org/msitools)
* binary [nssm.exe](https://nssm.cc/) [present]
* binary [rhsrvany.exe](https://github.com/rwmjones/rhsrvany) [optional]
* mkisofs

### Image Building
* make
* Packer >= 1.9.4
* cloud-utils
* qemu-utils (includes qemu-img)
* guestfs-tools (includes virt-sysprep)

It is recommended to install the latest version of Packer from [Hashicorp official repositories](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli#installing-packer). As a dependency, the Qemu Packer plugin will be installed as part of the build process.