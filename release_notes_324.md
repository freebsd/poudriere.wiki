# Release Notes

## 3.2.4
 - image: Initial pass at miniroot support
 - testport: Allow -B to work.
 - testport -n: Repurpose this as dry-run (the old flag was renamed to -P years ago).
 - bulk/testport: Properly error on invalid FLAVOR rather than silently dropping the port from the queue.
 - Document FLAVORS syntax in poudriere.8
 - Allow MAX_FILES_\<PKGBASE\> to override MAX_FILES
 - processonelog: Add case for #error
 - testport: Add some missing dependency assertions that bulk had.
 - pkgclean: Fix creating corrupt repository from the wrong place.
 - bulk: Fix a rare crash with incremental build checks involving the pkg-query cache.