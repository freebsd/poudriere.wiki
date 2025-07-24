# Release Notes

## 3.4.3

* jail -d: Properly delete '-C logs'
* jail -d: Properly pass -C argument
* jail -c: Properly cleanup files as expected
* jail -c: ensure JAILMNT is set when cleaning up
* Require ZROOTFS parent is already setup; avoid shadowing parent
* Raise tmpfs_data limit to 2GB.
* Fix build with bmake-20250630
* Pass FLAVOR to check_leftovers
* fetch: only update FreeBSD repo
