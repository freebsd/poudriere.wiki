# Release Notes

## 3.3.8
- options: Display which PORT_DBDIR is being used
- bulk/testport: Detect *new but disabled* OPTIONS
- distclean: Fix deleting from a corrupted list
  (distclean is known to be wrongly non-recursive still)
- bulk: Fix race with distfile fetch saving
- pkgclean: Don't spam about txz symlinks
- ports/jail: Only force -q for create/upate modes [fixes -l headers]
