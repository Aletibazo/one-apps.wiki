# Developer Information

## Repository structure

All code is located under `context-linux/src/` and structure follows the installation directory structure. Files for different environments/targets are picked by the tag, tags are part of the filename separated from the installation name by 2 hashes (`##`). Tags are dot-separated.

Examples:

* `script` - non-tagged file for all targets
* `script##systemd` - file tagged with **systemd**
* `script##systemd.rpm` - file tagged with **systemd** and **rpm**

## Contextualization scripts

Contextualization scripts, which are executed on every boot and during the reconfiguration, are located in `context-linux/src/etc/one-context.d/`. Scripts are divided into following 2 parts:

* local - pre-networking, prefixed with `loc-`
* post-networking, prefixed with `net-`

All other scripts, which are not prefixed with `loc-` or `net-`, are executed as a first during the post-networking contextualization stage.
