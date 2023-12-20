# Installing the Context Packages

To effortlessly run a Linux Guest with pre-installed contextualization packages, simply download one of the pre-built appliances from the [OpenNebula Marketplace](https://marketplace.opennebula.io/appliance) via the Sunstone interface.

Alternatively, if you prefer manual installation of the contextualization package, please refer to the instructions below. 

### RHEL 8.x (CentOS/AlmaLinux/RockyLinux/Oracle Linux 8.x)
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|-1.el8.noarch.rpm
# yum install -y epel-release
# yum install -y one-context-[0-9]*el8*rpm
# systemctl enable network.service
```

### RHEL 9.x (AlmaLinux/RockyLinux/Oracle Linux 9.x) and Fedora 36, 37
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|-1.el9.noarch.rpm
# yum install -y epel-release
# yum install -y one-context-[0-9]*el9*rpm
# systemctl enable network.service
```

### Debian/Ubuntu/Devuan
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context_|context_release|-1.deb
# apt-get purge -y cloud-init
# dpkg -i one-context_*deb || apt-get install -fy
```

### OpenSUSE 15 and Tumbleweed
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|-1.suse.noarch.rpm
# zypper --no-gpg-check install -y one-context-[0-9]*suse*rpm
```

### ALT Linux p9, p10, Sisyphus
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|-alt1.noarch.rpm
# apt-get install -fy one-context-[0-9]*alt*rpm
```

### Alpine Linux
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|-r1.apk
# apk add --allow-untrusted one-context-[0-9]*apk
```

### FreeBSD 12, 13
```bash
# wget https://github.com/OpenNebula/addon-context-linux/releases/download/v|context_release|/one-context-|context_release|_1.txz
# pkg install -y curl bash sudo base64 ruby open-vm-tools-nox11
# pkg install -y one-context-[0-9]*.txz
```
