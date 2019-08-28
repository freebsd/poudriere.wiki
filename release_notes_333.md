# Release Notes

## 3.3.3
 - Add usr/bin/wc to HLINK_FILES to workaround casper emulation issues in qemu-user
 - Add usr/bin/head to HLINK_FILES to workaround casper emulation issues in qemu-user
 - Show flavor in more messages.
 - ports -l: Fix error when no ports trees exist yet.
 - distclean: Remove empty directories when done.
 - Allow overriding default nullfs paths with NULLFS_PATHS.
 - Fix WRKDIR saving with FLAVOR'd origins
 - Expand securelevel check to handle MUTABLE_BASE=schg and TMPFS_WRKDIR/TMPFS_LOCALBASE.
 - testport: Fix make.conf not being respected for 'make config'
 - image: warn if MFSROOT may be too large
