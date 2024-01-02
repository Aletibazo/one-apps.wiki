## Build own package

### Requirements

* **Linux host**
* latest [msitools](https://wiki.gnome.org/msitools)
* binary [nssm.exe](https://nssm.cc/) [present]
* binary [rhsrvany.exe](https://github.com/rwmjones/rhsrvany) [optional]
* `mkisofs`

The service manager **NSSM** is the preferred tool to manage services because
it handles long running services better and more correctly (srvany/rhsrvany
fails to terminate its child processes on stop). NSSM is in public domain and
the binary is part of this repo. There are both 32bit and 64bit versions -
currently 32bit version is used because it covers broader set of systems.

If you wish to use rhsrvany instead then you must set the shell variable
`SRV_MANAGER` to `rhsrvany` otherwise it will default to `nssm`.

On RHEL (CentOS) and Fedora systems, the required binary
[rhsrvany.exe](https://github.com/rwmjones/rhsrvany) is distributed as part
of the package `virt-v2v` and placed into `/usr/share/virt-tools/rhsrvany.exe`.
Please copy the EXE into your local repository clone before creating the MSI.

### Steps

Script `generate.sh` builds the MSI package. It's a wrapper around
the `wixl` command from `msitools`. It reads the `package.wxs`, a package
definition in the WiX-like XML format. Package name or version can be
overridden by env. variables `NAME` and `VERSION`. For example:

```
$ TARGET=msi ./generate.sh
$ NAME=one-context TARGET=msi ./generate.sh
$ VERSION=1.0.0 TARGET=msi ./generate.sh
```

New package is created as `${NAME}-${VERSION}.msi`,
e.g. `one-context-1.0.0.msi` in the `out/` directory.

You can also built both the iso and msi targets like this:

```
$ ./generate-all.sh
```

Or with a different service manager and explicit version:

```
$ env SRV_MANAGER=rhsrvany VERSION=5.13 ./generate-all.sh
```

Please ignore following assertion on package build, which is caused
by skipping the attribute `Start` in tag `ServiceControl`. The parameter
is optional in WiX specification, but the `msitools` still counts with it.
Despite that, the package is built.

```
(wixl:22764): wixl-CRITICAL **: wixl_wix_builder_install_mode_to_event: assertion 'modeString != NULL' failed