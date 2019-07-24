# Release Notes

## 3.4.0 [WIP]
* jail -cu: Stop modifying /etc/login.conf in the jail. This is done at bulk jail startup now.
* Add DISALLOW_NETWORKING, fixes #689
* qemu: Add /usr/bin/wc and /usr/bin/head to HLINK_FILES.
* image: Add zsnapshot imagetype.
* Fix pkg 1.11 issue with devfs mount.
* bulk -a: Don't print ports in summary unless -v is used.
* Show FLAVOR in more places.
* ports -l: Fix error when no ports trees exist yet.
* testport -c: Fix make.conf not being respected for `make config`.
* image: Add sleep, ls, and ping to miniroot.