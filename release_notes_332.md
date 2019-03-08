# Release Notes

## 3.3.2
 * Revert SIGINFO progress indicator (#671)
 * Manpage updates.
 * ports: Stop passing through _MAKEOBJDIRPREFIX_ variable from host environment.
 * poudriere: Fix environment variables to passthrough quotes/spaces properly (#669).
 * jail -c -m src/null/tar: Fix regression; require -v when newvers.sh not available.
 * Show an error when some jail metadata lookups fail. 
 * poudriere-jail(8): Remove bogus line about -m null using null-mount during build (it doesn't).