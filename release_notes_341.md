# Release Notes

## 3.4.1
* allow native compliation for armv6 on armv7 arch as CPU-s are backward compatible
* Package fetch: Don't hard fail if remote repository is unavailable.
* image_zfs: Fix GPT+ZFS boot partition creation
* fix blacklist loading
* timestamp: handle error if memory allocation fails and a few others
* Update jquery, bootstrap, and DataTables
* poudriered: do not try to process an empty queue
* poudriere queue: add support for status, list, reload
* poudriered: fix crash when reporting status
* jails: allow mlock withing jails, this is necessary to build dotnet
