# Release Notes

## 3.5.0 [WIP]

- Add new poudriere audit command to check repositories for vulnerable packages
- bulk/testport: Show jail id in build log
- bulk: Stop populating per-directory git hashes into ports.
  This was redundant with top-level git hash and was too expensive.
- bulk: Enable IMMUTABLE_BASE by default.
- poudriere: Include both etc/poudriere.conf and poudriere.d/poudriere.conf