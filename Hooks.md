Hooks should be installed to _/usr/local/etc/poudriere.d/hooks/HOOKNAME.sh_

  Each hook is called with the following environment:

| Name                 | Description
|----------------------|------------
| BUILD_URL            | URL for the build.
| BUILDNAME            | The configured build name.
| LOG_URL              | URL for the logs.
| POUDRIERE_BUILD_TYPE | Currently always **bulk**
| POUDRIERE_DATA       | Path to configured _/usr/local/poudriere/data_.
| POUDRIERED           | Path to configured _/usr/local/etc/poudriere.d_.
| JAILNAME             | The configured jail name.
| PTNAME               | The configured ports tree name.
| SETNAME              | The configured set name (from -z)
| MASTERNAME           | Master Jail name, i.e. *JAILNAME-PTNAME-SETNAME*
| MASTERMNT            | Path to the master reference jail. This is cloned for each builder.
| PACKAGES             | Path to the packages directory for this build.

The following hooks currently exist:

| Hook name | Event   | Description                             | Arguments
|-----------|---------|-----------------------------------------|----------
| jail      | start   | Called when the master jail starts.     |
| jail      | stop    | Called when the master jail is stopped. |
| pkgbuild  | skipped | Called for skipped port builds.         | origin pkgname dependent_origin
| pkgbuild  | ignored | Called for ignored port builds.         | origin pkgname reason
| pkgbuild  | failed  | Called for failed port builds.          | port pkgname phase
| pkgbuild  | success | Called for successful port builds.      | port pkgname
| bulk      | start   | Called when bulk starts.                |
| bulk      | done    | Called when bulk stops.                 | #built #failed #ignored #skipped