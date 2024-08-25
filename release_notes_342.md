# Release Notes

## 3.4.2
* jail -m pkgbase: Validate -U is given.
* poudriere-jail.8: Clarify -m pkgbase usage with -U flag.
* bulk/testport -i: Add an INTERACTIVE_SHELL var to replace csh.
* bulk package stashing: Block SIGINT while in here.
* testport/bulk -i: Fix portdir lookup with overlays
* testport/bulk -i: Fix motd display after it was moved to /var/run/motd
* testport/bulk -i: Fix handling for sh and csh
* testport: Don't delete /compat/linux
* Fix MD5 deprecated error with cpdup with maintainer-mode
* Revert "fix label of `time` column"
* Restore code improperly deleted in "jexecd: remove feature"
* download_from_repo: Use same ABI check as delete_old_pkg
* Trim a recent stray space, and ignore os-release start error
* Restore code incorrectly dropped for subpackages
* locked_mkdir: Fix a SIGALRM leaking out on error.
* jail: Fix pkgbase jail creation
* jail: pkgbase: Add IGNORE_OSVERSION=yes
* jail: pkgbase: Re-enable FreeBSD repository after creation
* Remove trailing `_*` from pkg version
* poudriere.css: Adapt to latest DataTables style to avoid unreadable tables
* fix git url documentation in poudriere.conf.sample
* jail: use make.conf in jail creation