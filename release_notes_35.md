# Release Notes

## 3.5.0 [WIP]

- Add new poudriere audit command to check repositories for vulnerable packages
- bulk/testport: Show jail id in build log
- bulk: Stop populating per-directory git hashes into ports.
  This was redundant with top-level git hash and was too expensive.
- bulk: Enable IMMUTABLE_BASE by default.
- poudriere: Include both etc/poudriere.conf and poudriere.d/poudriere.conf

# AI Summary

# poudriere-devel Release Notes (Unreleased)

Changes shipped to `ports-mgmt/poudriere-devel` between
`3.3.0-1748-gd75f4e1dc4` and `3.3.0-2565-g0198103a3` that have not
been merged into a `ports-mgmt/poudriere` release (latest 3.4.8).

---

## Major Features

- bulk -t / testport: Enable errors for undeclared shared library
  dependencies (PROXYDEPS_FATAL).
  *(Note: subsequently reverted — see Compatibility section.)*
- Add poudriere-repo(8) to rebuild repo.
- Add new poudriere audit command to check repositories for vulnerable packages
- Add a 'pkgrepo publish' hook.
  See <https://github.com/freebsd/poudriere/wiki/hooks>
  Called from bulk, testport, pkgclean, repo.
- poudriere -s var[=value]: Inherit from env or set var default.
- Allow MAX_(MEMORY|FILES)_pkgname="" to override global value.
- bulk PKG_NO_VERSION_FOR_DEPS: Add a ORPHAN_SHLIB_REBUILD_IGNORELIST
  to list packages to not rebuild on missed shlibs. These ports likely
  are failing stage-qa.
- bulk: Major changes for incremental build with PKG_NO_VERSION_FOR_DEPS=yes
- Support MAX_EXECUTION_TIME_$pkgbase in poudriere.conf

---

## bulk / testport

### New Behavior

- bulk build log: Record times(1) at start and end.
- gather_distfiles: symlink to existing files rather than copy.
  This saves IO and space during the build.
- bulk log: Also show jail name.
- bulk -v: Show logfile location for failed builds.
- bulk: set PKG_REPRODUCIBLE=yes by default.
- bulk: Change WRKDIR_ARCHIVE_FORMAT default to txz.
- bulk: For shlib rebuild show specific reason.
- bulk: Always save the datadir listing to logdir even on success.
- bulk: More errors from parallel jobs checked.
- bulk: Save queue dir listing to builddir/.poudriere.datadir% on failure.
- build_repo: Remove old {data,packagesite}.txz files if found.
- bulk: Enable IMMUTABLE_BASE by default.
  *(Note: subsequently reverted — see Compatibility section.)*
- timestamp: Forward signals TERM,ALRM,INT,HUP.
- timestamp: Support sub-second resolution/units.
- Add fallback-compat for `nproc` and `date -I`.
- testport: Default to not forcing TRYBROKEN; require -T.

### Fixes

- bulk: Fix ancient queue race resulting in crashed builder during
  'starting'.
- bulk: Fix ref jail sticking around after detecting a crashed
  builder.
- bulk jail: /distfiles is now properly kept read-only.
- PKG_NO_VERSION_FOR_DEPS=yes: Ensure delete_pkg() is called on
  shlib-rebuilt package. This fixes using PKG_HASH=yes resulting in
  pkg-upgrade(8) SQL constraint errors.
- Fix PKG_HASH not using proper timestamp for build cache.
- pkgclean -f: Fix not installing pkg into jail after recent change.
- bulk: Hide bmake read-only /usr/obj warning during ports env setup.
- bulk: urlencode '+' in link to web.
- Fix some inconsistent SIGINT cleanup races.
- bulk shlib tracking: Don't consider base libprivate*.so as missing.
- bulk shlib tracking: Remove the 'misses all libraries' case;
  always print a specific library that is missing.
- shlib tracking: Do a rebuild for unknown libraries
- bulk/testport: Fix caching of fetched distfiles for flavored-ports
- bulk: Fix an old build queue race that could lead to "stuck_in_queue".
- bulk: Fix a new error with saving datadir.
- bulk: Fix builds getting stuck in 'build_port_done'.
- bulk: Fix racy shared data reading/writing
- bulk: Fix detection of crashed build jobs.
- bulk: Fix shlib checking for pkg-devel
- bulk: Fix shlib tracking for devel/abseil
- bulk: Fixes download_from_repo_post_delete assertion
- logclean: Fix empty build log directory removal with multiple jails
- logclean: Fix some race errors.
- testport: Fix deleting existing packages (regression from Sep 2025)
- testport: Fix testing of an IGNORE/BROKEN port.
- testport: Fix fetching the port-to-test (which could cause a -1 stats error)
- testport: Fix an error when not running in a git checkout.
- testport: Fix TIMESTAMP_LOGS not working due to jobs handling
- testport/bulk: Pass FLAVOR to check_leftovers
- testport: Fix -c
- testport: Don't fetch package being tested
- testport/bulk -i: If suing to nobody don't land in /root.
- bulk/testport SIGINFO: Avoid error if trap starts with set -u.
- bulk/testport: Show jail id in build log
- fetch: only update FreeBSD repo
- auto_lib_depends: stop considering LIB_DEPENDS as RUN_DEPENDS

---

## jail / pkgbase

- jail: pkgbase creation fixes for 15.0
- jail: Use the real path
- jail: Do not run make in jails without src
- jail: commands using make will use `make -s` if not running in
  verbose mode
- jail -d -C: Allow rerunning and fix much of -C handling.
- jail -d: Properly pass -C argument
- jail -d: Properly delete '-C logs'
- jail -c: Properly cleanup files as expected
- jail -c: ensure JAILMNT is set when cleaning up
- shlib: Fix 32-bit handling with pkg-2
- pkg signing: Add support for non-rsa PUBKEY signatures
- jail pkgbase: Recreate clean snapshot after upgrade
- pkgbase: Fix building packages after "jail -cu: Don't include
  build-time make.conf files into jail's clean snapshot"
- jails: Check for mlock support now.
- Fix qemu error executing `service qemu_user_static onestart` rather
  than advising it.
- bulk: Fix IMMUTABLE_BASE=schg not working with qemu
- bulk/testport -i + qemu: Allow su(1) to work. This could manifest
  like: "su: who are you?"
- Require ZROOTFS parent is already setup; avoid shadowing parent

---

## image / image-zfs

- image: Use gptboot.efi in place of loader.efi to support bootme
  and bootonce
- image: Enable space optimisation and disable minfree on read-only
  firmware images
- image: Set a GPT label for EFI partition
- image: Generate the upgrade image too
- image zfs: Populate /etc/fstab with efi mount.
- image: Skip lines with a comment in pkg list
- image-zfs: Use default 'checksum=on'
- image-zfs: Support optional zpool compatibility flag
- image_zfs: Allow '-_.' in imagename/snapshot
- image: Apply efiboot0 label to each mkimg(1)
- image: Allow TMPFS_ALL=1 (or USE_TMPFS=image) to work
- image: Allow to fix ownership and permission on files copied from
  the overlay directory.
- image: Skip pmbr or gptboot bootloaders on architectures that
  don't generate them.
- image: Fix setting hostname when crossbuilding images
- poudriere-image.8: Document ZFS compat -C options
- destroyfs: Cleanup tmpfs mountpoints. (such as image cleanup)

---

## pkgclean

- pkgclean: Handle KEEP_OLD_PACKAGES_COUNT limiting
- pkgclean: Handle stale pkg-cache files
- pkgclean hook: Pass in FORCE_BUILD_REPO

---

## Web UI

- Use ISO 8601 date format in more places (logs)
- Web: Sort latest date first
- Raise tmpfs_data limit to 2GB
- bulk: Add an "inspected" stat to help track shlib recheck needs
- bulk: Rename 'to build' to 'remaining'
- Web: Fix "Inspected" error
- Web: Fix "Elapsed" display
- Web: Fix "Results" links
- Web: Fix color of "inspected" in "loading bar"
- html: Avoid numeric error during SIGTERM.
- bulk: Fix web ui not showing full IGNORE reason for Queued ports
- bulk/testport: Show jail id in build log

---

## Hooks / Audit / Repo

- Add a 'pkgrepo publish' hook.
  Called from bulk, testport, pkgclean, repo.
- Add poudriere-repo(8) to rebuild repo.
- Add new poudriere audit command to check repositories for
  vulnerable packages
- Hooks: Remove example.org from hook examples

---

## Internals & Subsystems

- write_atomic: Add a C implementation
- Fix 'Z' randomly showing in various places and breaking
  functionality
- Use system ruleset 4 for creating jail and allow override with
  devfs_ruleset in poudriere.conf

---

## Compatibility / Deprecations

- Revert "testport/bulk -t: Make stage-qa library dependencies check
  fatal." — reverts the PROXYDEPS_FATAL=yes change.
- Revert IMMUTABLE_BASE default to "no".
- bulk: -S was removed. The new PKG_NO_VERSION_FOR_DEPS feature
  replaces it for incremental builds.
  *(Note: bulk: Restore -S appeared in a later update — this removal
  was also subsequently reconsidered.)*
