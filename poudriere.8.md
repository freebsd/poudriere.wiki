### This page is auto-generated from src/bin/poudriere.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="selflink" href="#NAME">NAME</a></h1>
<b class="Nm" title="Nm">poudriere</b> &#x2014; <span class="Nd" title="Nd">bulk
  package builder and port tester</span>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="selflink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><b class="Nm" title="Nm">poudriere</b></td>
    <td><b class="Cm" title="Cm">command</b>
      <b class="Cm" title="Cm">subcommand</b>
      [<span class="Op"><var class="Ar" title="Ar">options</var></span>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="selflink" href="#DESCRIPTION">DESCRIPTION</a></h1>
The <b class="Nm" title="Nm">poudriere</b> tool is used to build packages from
  the ports tree. It can also be used to test a single port.
<h1 class="Sh" title="Sh" id="GLOBAL_OPTIONS"><a class="selflink" href="#GLOBAL_OPTIONS">GLOBAL
  OPTIONS</a></h1>
<b class="Nm" title="Nm">poudriere</b> accepts a global option:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#e"><b class="Fl" title="Fl" id="e">-e</b></a>
    <var class="Ar" title="Ar">etcdir</var></dt>
  <dd class="It-tag">Path to the directory where poudriere will find its
      configuration data. See <a class="Sx" title="Sx" href="#FILES">FILES</a>
      and <a class="Sx" title="Sx" href="#ENVIRONMENT">ENVIRONMENT</a> for more
      information.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#A"><b class="Fl" title="Fl" id="A">-A</b></a></dt>
  <dd class="It-tag">Force color support, even if not in a TTY.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#N"><b class="Fl" title="Fl" id="N">-N</b></a></dt>
  <dd class="It-tag">Disable color support.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
</dl>
<h1 class="Sh" title="Sh" id="COMMANDS"><a class="selflink" href="#COMMANDS">COMMANDS</a></h1>
The first argument to <b class="Nm" title="Nm">poudriere</b> must be a
  <b class="Cm" title="Cm">command</b> from the following list:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;">bulk</dt>
  <dd class="It-tag">This command makes a ready-to-export package tree, and
      fills it with binary packages built from a given list of ports. During the
      build, hit ^T to send <code class="Dv" title="Dv">SIGINFO</code> and get
      stats and progress back.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">image</dt>
  <dd class="It-tag">This command allows you to create images.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">jail</dt>
  <dd class="It-tag">This command allows you to manage the jails used by
      <b class="Nm" title="Nm">poudriere</b> which are building environments
      differing by OS version and architecture.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">ports</dt>
  <dd class="It-tag">This command allows you to manage different portstrees
      which will be used by <b class="Nm" title="Nm">poudriere</b> (create,
      update and delete portstrees).</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">testport</dt>
  <dd class="It-tag">This command, mainly targeted at ports developers, launches
      a test on a given port (useful before submitting/committing a port).</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">options</dt>
  <dd class="It-tag">This command allows to configure the options for a given
      port</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">logclean</dt>
  <dd class="It-tag">This command will cleanup old logfiles</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">distclean</dt>
  <dd class="It-tag">This command will cleanup old distfiles</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">pkgclean</dt>
  <dd class="It-tag">This command will cleanup old and unwanted packages</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">queue</dt>
  <dd class="It-tag">This command allows a non-root user to queue
      <b class="Nm" title="Nm">poudriere</b> commands. It is currently
      <b class="Sy" title="Sy">EXPERIMENTAL</b>. Using it requires starting
      <b class="Sy" title="Sy">poudriered</b> via the provided rc script.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">status</dt>
  <dd class="It-tag">This command shows status of current and previous
    builds</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">version</dt>
  <dd class="It-tag">Show version of
    <b class="Nm" title="Nm">poudriere</b>.</dd>
</dl>
<h1 class="Sh" title="Sh" id="SUBCOMMANDS"><a class="selflink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
Here are the list of subcommands and associated options supported by
  <b class="Nm" title="Nm">poudriere</b>, sorted by
  <b class="Cm" title="Cm">command</b> order.
<h2 class="Ss" title="Ss" id="bulk"><a class="selflink" href="#bulk">bulk</a></h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a></dt>
  <dd class="It-tag">Build all ports in the tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      build. Ports must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed. Multiple <b class="Fl" title="Fl">-f</b>
      <var class="Ar" title="Ar">file</var> arguments may be specified at
    once.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
See <a class="Sx" title="Sx" href="#FLAVORS">FLAVORS</a> for supported FLAVORS
  syntax.
<div class="Pp"></div>
See <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> to know how
  to build binary packages with options that differs from defaults.
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">bulk</b>
  command.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#B"><b class="Fl" title="Fl" id="B">-B</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specify which buildname to use. By default
      <var class="Ar" title="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This
      can be used to resume a previous build and use the same log and URL paths.
      Resuming a build will not retry built/failed/skipped/ignored
    packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Clean <i class="Em" title="Em">all</i> previously built
      packages and logs.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#C"><b class="Fl" title="Fl" id="C">-C</b></a></dt>
  <dd class="It-tag">Clean only the packages specified on the command line or in
      in the file given in <b class="Fl" title="Fl">-f</b>
      <var class="Ar" title="Ar">file</var>. Implies
      <b class="Fl" title="Fl">-c</b> for <b class="Fl" title="Fl">-a</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#F"><b class="Fl" title="Fl" id="F">-F</b></a></dt>
  <dd class="It-tag">Only fetch from original MASTER_SITES. Skip
      <span class="Ux">FreeBSD</span> mirrors.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Run the bulk build on the jail named
      <var class="Ar" title="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#J"><b class="Fl" title="Fl" id="J">-J</b></a>
    <var class="Ar" title="Ar">number[:number]</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar" title="Ar">number</var> jobs will run in parallel for a
      bulk build. The optional second <var class="Ar" title="Ar">number</var> is
      the number of jobs used for the steps before the build, they are more IO
      bound than CPU bound, so you may want to use a different number. The
      default pre-build value is 1.25 times the value of the build value.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#i"><b class="Fl" title="Fl" id="i">-i</b></a></dt>
  <dd class="It-tag">Interactive mode. Enter jail for interactive testing and
      automatically cleanup when done. A local
      <a class="Xr" title="Xr">pkg.conf(5)</a> repository configuration will be
      installed to
      <i class="Pa" title="Pa">LOCALBASE/etc/pkg/repos/local.conf</i> so that
      <a class="Xr" title="Xr">pkg(8)</a> can be used with any existing packages
      built for the jail. The <span class="Ux">FreeBSD</span> repository will be
      disabled by default.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#I"><b class="Fl" title="Fl" id="I">-I</b></a></dt>
  <dd class="It-tag">Advanced Interactive mode. Leaves jail running with ports
      installed after test. When done with the jail you will need to manually
      shut it down:
    <div class="D1"><code class="Li">poudriere jail -k -j JAILNAME.</code></div>
    As with <b class="Fl" title="Fl">-i</b> this will install a
      <a class="Xr" title="Xr">pkg.conf(5)</a> file for
      <a class="Xr" title="Xr">pkg(8)</a> usage.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Dry run. Show what would be done, but do not actually build
      or delete any packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#N"><b class="Fl" title="Fl" id="N">-N</b></a></dt>
  <dd class="It-tag">Do not build package repository or INDEX when build is
      completed.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">This flag specifies on which ports
      <var class="Ar" title="Ar">tree</var> the bulk build will be done.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#R"><b class="Fl" title="Fl" id="R">-R</b></a></dt>
  <dd class="It-tag">Clean RESTRICTED packages after building.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#S"><b class="Fl" title="Fl" id="S">-S</b></a></dt>
  <dd class="It-tag">Don't recursively rebuild packages affected by other
      packages requiring incremental rebuild. This may result in broken packages
      if the ones they depend on are updated, are not ABI-compatible, and were
      not properly <b class="Sy" title="Sy">PORTREVISION</b> bumped.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#t"><b class="Fl" title="Fl" id="t">-t</b></a></dt>
  <dd class="It-tag">Add some testing to the specified ports. Add
      <b class="Fl" title="Fl">-r</b> to recursively test all port dependencies
      as well. Currently uninstalls the port, and disable parallel jobs for
      make. When used with <b class="Fl" title="Fl">-a</b> then
      <b class="Fl" title="Fl">-rk</b> are implied.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#r"><b class="Fl" title="Fl" id="r">-r</b></a></dt>
  <dd class="It-tag">Recursively test all dependencies as well. This flag is
      automatically set when using <b class="Fl" title="Fl">-at</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#k"><b class="Fl" title="Fl" id="k">-k</b></a></dt>
  <dd class="It-tag">When using <b class="Fl" title="Fl">-t</b> do not consider
      failures as fatal. Do not skip dependent ports on findings. This flag is
      automatically set when using <b class="Fl" title="Fl">-at</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#T"><b class="Fl" title="Fl" id="T">-T</b></a></dt>
  <dd class="It-tag">Try building BROKEN ports by defining TRYBROKEN for the
      build.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#w"><b class="Fl" title="Fl" id="w">-w</b></a></dt>
  <dd class="It-tag">Save WRKDIR on build failure. The WRKDIR will be tarred up
      into <b class="Sy" title="Sy">${POUDRIERE_DATA}/wrkdirs</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for
      examples of how this is used.</dd>
</dl>
<h2 class="Ss" title="Ss" id="image"><a class="selflink" href="#image">image</a></h2>
WARNING: This is still considered as ALPHA.
<dl class="Bl-tag" style="margin-left: 19.80ex;">
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a>
    <var class="Ar" title="Ar">overlaydir</var></dt>
  <dd class="It-tag">This specifies an extra directory whose contents will be
      copied directly into the final image, starting from the root.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">packagelist</var></dt>
  <dd class="It-tag">This specifies a list of packages to be pre-installed in
      the final image.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#h"><b class="Fl" title="Fl" id="h">-h</b></a>
    <var class="Ar" title="Ar">hostname</var></dt>
  <dd class="It-tag">This specifies the hostname used for the image. Defaults to
      <var class="Ar" title="Ar">poudriere-image</var>.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">This argument specifies the name of the jail that is
    used.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#m"><b class="Fl" title="Fl" id="m">-m</b></a>
    <var class="Ar" title="Ar">overlaydir</var></dt>
  <dd class="It-tag">Build a miniroot image as well (for tar type images), and
      copy this directory into the miniroot image.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">This specifies the name of the resulting image.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#o"><b class="Fl" title="Fl" id="o">-o</b></a>
    <var class="Ar" title="Ar">outputdir</var></dt>
  <dd class="It-tag">This argument specifies directory where the resulting image
      will be created.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">This argument specifies the name of the ports tree that is
      used.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#s"><b class="Fl" title="Fl" id="s">-s</b></a>
    <var class="Ar" title="Ar">size</var></dt>
  <dd class="It-tag">This specifies the maximum size of the image that gets
      build.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#t"><b class="Fl" title="Fl" id="t">-t</b></a>
    <var class="Ar" title="Ar">type</var></dt>
  <dd class="It-tag">This specifies the type of image to create:
    <dl class="Bl-tag" style="margin-left: 16.20ex;">
      <dt class="It-tag" style="margin-left: -16.20ex;">iso</dt>
      <dd class="It-tag">An ISO 9660 format image.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">iso+mfs</dt>
      <dd class="It-tag">An ISO 9660 format image where the root filesystem gets
          MFS mounted.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">iso+zmfs</dt>
      <dd class="It-tag">An ISO 9660 format image where the root filesystem is
          LZ77 compressed and gets MFS mounted.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">usb</dt>
      <dd class="It-tag">A GPT-layout prepared UFS2 image containing a UEFI boot
          loader.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">usb+mfs</dt>
      <dd class="It-tag">A GPT-layout prepared UFS2 image containing a UEFI boot
          loader where the root filesystem gets MFS mounted.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">usb+zmfs</dt>
      <dd class="It-tag">A GPT-layout prepared UFS2 image containing a UEFI boot
          loader where the root filesystem is LZ77 compressed and gets MFS
          mounted.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">rawdisk</dt>
      <dd class="It-tag">A raw UFS2, softupdates-enabled, disk image.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">zrawdisk</dt>
      <dd class="It-tag">A raw ZFS disk image.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">tar</dt>
      <dd class="It-tag">An XZ-compressed tarball.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">firmware</dt>
      <dd class="It-tag">A nanobsd style image with a GPT partitions and a UEFI
          boot loader.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">rawfirmware</dt>
      <dd class="It-tag">A raw disk image.</dd>
      <dt class="It-tag" style="margin-left: -16.20ex;">embedded</dt>
      <dd class="It-tag">Create a u-boot ready embedded image.</dd>
    </dl>
  </dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#X"><b class="Fl" title="Fl" id="X">-X</b></a>
    <var class="Ar" title="Ar">excludefile</var></dt>
  <dd class="It-tag">This specifies a list of files to exclude from the final
      image.</dd>
  <dt class="It-tag" style="margin-left: -19.80ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build.</dd>
</dl>
<h2 class="Ss" title="Ss" id="jail"><a class="selflink" href="#jail">jail</a></h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Creates a jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#d"><b class="Fl" title="Fl" id="d">-d</b></a></dt>
  <dd class="It-tag">Deletes a jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#i"><b class="Fl" title="Fl" id="i">-i</b></a></dt>
  <dd class="It-tag">Show information about a jail. See also
      <b class="Cm" title="Cm">status</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#l"><b class="Fl" title="Fl" id="l">-l</b></a></dt>
  <dd class="It-tag">List all poudriere jails.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">When combined with <b class="Fl" title="Fl">-l</b>, only
      display jail name.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#s"><b class="Fl" title="Fl" id="s">-s</b></a></dt>
  <dd class="It-tag">Starts a jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#k"><b class="Fl" title="Fl" id="k">-k</b></a></dt>
  <dd class="It-tag">Kills a jail (stops it).</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#r"><b class="Fl" title="Fl" id="r">-r</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Rename a jail to
    <var class="Ar" title="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#u"><b class="Fl" title="Fl" id="u">-u</b></a></dt>
  <dd class="It-tag">Update a jail.</dd>
</dl>
<div class="Pp"></div>
Except for <b class="Fl" title="Fl">-l</b>, all of the subcommands require the
  <b class="Fl" title="Fl">-j</b> option (see below).
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">jail</b>
  command.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#b"><b class="Fl" title="Fl" id="b">-b</b></a></dt>
  <dd class="It-tag">Build the source provided with the -m src=PATH option.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#J"><b class="Fl" title="Fl" id="J">-J</b></a>
    <var class="Ar" title="Ar">number</var></dt>
  <dd class="It-tag">The <var class="Ar" title="Ar">number</var> of make jobs
      will run in parallel for buildworld. Defaults to the number of CPUs
      reported by: sysctl hw.ncpu.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#q"><b class="Fl" title="Fl" id="q">-q</b></a></dt>
  <dd class="It-tag">Remove the header when <b class="Fl" title="Fl">-l</b> is
      the specified mandatory option. Otherwise, it has no effect.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar" title="Ar">name</var> of the
      jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a>
    <var class="Ar" title="Ar">version</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar" title="Ar">version</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. If you are using
      method ftp then the <var class="Ar" title="Ar">version</var> should in the
      form of: 9.0-RELEASE. If you are using method of svn then the
      <var class="Ar" title="Ar">version</var> should be in the form of git or
      svn branches: stable/9 or head for CURRENT. Other methods only use the
      value for display.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a>
    <var class="Ar" title="Ar">architecture</var></dt>
  <dd class="It-tag">Specifies which
      <var class="Ar" title="Ar">architecture</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. (Default: same as
      host)</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#m"><b class="Fl" title="Fl" id="m">-m</b></a>
    <var class="Ar" title="Ar">method</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar" title="Ar">method</var> to
      use to create the jail. (default: <b class="Sy" title="Sy">http</b>)
    <div class="Pp"></div>
    Pre-built distribution options:
    <dl class="Bl-tag" style="margin-left: 18.60ex;">
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">allbsd</b></dt>
      <dd class="It-tag">Use
          <a class="Lk" title="Lk" href="http://www.allbsd.org.">http://www.allbsd.org.</a></dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">ftp</b>
        <b class="Sy" title="Sy">http</b></dt>
      <dd class="It-tag">Fetch from configured
          <b class="Sy" title="Sy">FREEBSD_HOST</b> variable from
          <i class="Pa" title="Pa">poudriere.conf</i>.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">ftp-archive</b></dt>
      <dd class="It-tag">Fetch from
          <a class="Lk" title="Lk" href="http://ftp-archive.freebsd.org.">http://ftp-archive.freebsd.org.</a></dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">null</b></dt>
      <dd class="It-tag">This option can be used to import an existing directory
          that already contains an installed system. The path must be specified
          with <b class="Fl" title="Fl">-M</b>
          <var class="Ar" title="Ar">path</var>. It is expected that this
          directory be installed to with the following:
        <div class="Pp"></div>
        <div class="Bd" style="margin-left: 5.00ex;">
        <pre class="Li">
/usr/src# make installworld DESTDIR=PATH DB_FROM_SRC=1 
/usr/src# make distrib-dirs DESTDIR=PATH DB_FROM_SRC=1 
/usr/src# make distribution DESTDIR=PATH DB_FROM_SRC=1
        </pre>
        </div>
        <div class="Pp"></div>
        The path will be null-mounted during builds. It will not be copied at
          the time of running <b class="Nm" title="Nm">jail</b>. Deleting the
          jail will attempt to revert any files changed by poudriere.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">src=PATH</b></dt>
      <dd class="It-tag">Install from the given src directory at
          <b class="Sy" title="Sy">PATH</b>. This directory will not be built
          from. It is expected that it is already built and maps to a
          corresponding <i class="Pa" title="Pa">/usr/obj</i> directory.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">tar=PATH</b></dt>
      <dd class="It-tag">Install from the tarball at the given
          <b class="Sy" title="Sy">PATH</b>. Note that this method requires the
          tarball contains the <i class="Pa" title="Pa">/usr/src</i> files as
          well if you plan to build any port containing modules.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">url=PATH</b></dt>
      <dd class="It-tag">Fetch from given <b class="Sy" title="Sy">PATH</b>. Any
          URL supported by <a class="Xr" title="Xr">fetch(1)</a> can be used.
          For example:
        <div class="D1"><code class="Li">url=file:///mirror/10.0</code></div>
      </dd>
    </dl>
    <div class="Pp"></div>
    Build from source options:
    <dl class="Bl-tag" style="margin-left: 18.60ex;">
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">git</b>
        <b class="Sy" title="Sy">git+http</b>
        <b class="Sy" title="Sy">git+https</b>
        <b class="Sy" title="Sy">git+ssh</b></dt>
      <dd class="It-tag">Will use git, the -v flag to set the branch name and
          the <b class="Sy" title="Sy">GIT_BASEURL</b> variable in
          <i class="Pa" title="Pa">poudriere.conf</i>.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">src=PATH</b></dt>
      <dd class="It-tag">With the <b class="Fl" title="Fl">-b</b> flag, the src
          tree will be copied into the jail and built.</dd>
      <dt class="It-tag" style="margin-left: -18.60ex;"><b class="Sy" title="Sy">svn</b>
        <b class="Sy" title="Sy">svn+file</b>
        <b class="Sy" title="Sy">svn+http</b>
        <b class="Sy" title="Sy">svn+https</b></dt>
      <dd class="It-tag">Will use SVN and the
          <b class="Sy" title="Sy">SVN_HOST</b> variable in
          <i class="Pa" title="Pa">poudriere.conf</i>.</dd>
    </dl>
  </dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">filesystem</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar" title="Ar">filesystem</var>
      name (${ZPOOL}/jails/filesystem).</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#K"><b class="Fl" title="Fl" id="K">-K</b></a>
    <var class="Ar" title="Ar">kernelname</var></dt>
  <dd class="It-tag">Install the jail with a kernel. If the
      <var class="Ar" title="Ar">kernelname</var> is an empty string GENERIC
      will be used. If installing from ftp then the default kernel will be
      installed what ever the <var class="Ar" title="Ar">kernelname</var> value
      is.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#M"><b class="Fl" title="Fl" id="M">-M</b></a>
    <var class="Ar" title="Ar">mountpoint</var></dt>
  <dd class="It-tag">Gives an alternative
      <var class="Ar" title="Ar">mountpoint</var> when creating jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">This specifies which port tree to start/stop the jail
    with.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#P"><b class="Fl" title="Fl" id="P">-P</b></a>
    <var class="Ar" title="Ar">patch</var></dt>
  <dd class="It-tag">Apply the specified <var class="Ar" title="Ar">patch</var>
      to the source tree before building the jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#S"><b class="Fl" title="Fl" id="S">-S</b></a>
    <var class="Ar" title="Ar">srcpath</var></dt>
  <dd class="It-tag">Use the specified <var class="Ar" title="Ar">srcpath</var>
      as the <span class="Ux">FreeBSD</span> source tree mounted inside the jail
      or from the host for <b class="Fl" title="Fl">-m</b>
      <var class="Ar" title="Ar">null</var>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#t"><b class="Fl" title="Fl" id="t">-t</b></a>
    <var class="Ar" title="Ar">version</var></dt>
  <dd class="It-tag">instead of upgrading to the latest security fix of the jail
      version, you can jump to the new specified
      <var class="Ar" title="Ar">version</var>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to start/stop the jail with.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#x"><b class="Fl" title="Fl" id="x">-x</b></a></dt>
  <dd class="It-tag">Build the native-xtools target using the host's
      <i class="Pa" title="Pa">/usr/src</i> tree and copy this into the jail.
      The use of <i class="Pa" title="Pa">/usr/src</i> is due to a bug in the
      native-xtools build which does not allow it to be built from the jail's
      own source. Used exclusively for cross building a ports set, typically via
      qemu-user tools.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#C"><b class="Fl" title="Fl" id="C">-C</b></a>
    <var class="Ar" title="Ar">data</var></dt>
  <dd class="It-tag">Clean poudriere <var class="Ar" title="Ar">data</var>
      folders when deleting a jail. Only used for
      <b class="Sy" title="Sy">-d</b> option.
    <div class="Pp"></div>
    <i class="Pa" title="Pa">data</i> options are the following:
    <dl class="Bl-tag" style="margin-left: 15.00ex;">
      <dt class="It-tag" style="margin-left: -15.00ex;"><b class="Sy" title="Sy">all</b></dt>
      <dd class="It-tag" style="width: auto;">&#x00A0;</dd>
      <dt class="It-tag" style="margin-left: -15.00ex;"><b class="Sy" title="Sy">cache</b></dt>
      <dd class="It-tag" style="width: auto;">&#x00A0;</dd>
      <dt class="It-tag" style="margin-left: -15.00ex;"><b class="Sy" title="Sy">logs</b></dt>
      <dd class="It-tag" style="width: auto;">&#x00A0;</dd>
      <dt class="It-tag" style="margin-left: -15.00ex;"><b class="Sy" title="Sy">packages</b></dt>
      <dd class="It-tag" style="width: auto;">&#x00A0;</dd>
      <dt class="It-tag" style="margin-left: -15.00ex;"><b class="Sy" title="Sy">wkrdirs</b></dt>
      <dd class="It-tag" style="width: auto;">&#x00A0;</dd>
    </dl>
  </dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#D"><b class="Fl" title="Fl" id="D">-D</b></a></dt>
  <dd class="It-tag">When creating the jail from a git checkout, clone it with
      the full history instead of a --depth=1.</dd>
</dl>
<h2 class="Ss" title="Ss" id="ports"><a class="selflink" href="#ports">ports</a></h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Creates a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#d"><b class="Fl" title="Fl" id="d">-d</b></a></dt>
  <dd class="It-tag">Deletes a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#l"><b class="Fl" title="Fl" id="l">-l</b></a></dt>
  <dd class="It-tag">List all available ports trees.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#u"><b class="Fl" title="Fl" id="u">-u</b></a></dt>
  <dd class="It-tag">Update a ports tree.</dd>
</dl>
<div class="Pp"></div>
Except for <b class="Fl" title="Fl">-l</b>, all of the subcommands require the
  <b class="Fl" title="Fl">-p</b> switch (see below).
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">ports</b>
  command.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#B"><b class="Fl" title="Fl" id="B">-B</b></a>
    <var class="Ar" title="Ar">branch</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar" title="Ar">branch</var> to
      checkout when using the <b class="Sy" title="Sy">svn</b> or
      <b class="Sy" title="Sy">git</b> methods. (Default: head/master)</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#F"><b class="Fl" title="Fl" id="F">-F</b></a></dt>
  <dd class="It-tag">When used with <b class="Fl" title="Fl">-c</b>, only create
      the needed file systems (for ZFS) and directories, but do not populate
      them.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#M"><b class="Fl" title="Fl" id="M">-M</b></a>
    <var class="Ar" title="Ar">mountpoint</var></dt>
  <dd class="It-tag">Path to the source of a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">filesystem</var></dt>
  <dd class="It-tag">The name of the <var class="Ar" title="Ar">filesystem</var>
      to create for the ports tree. If 'none' then do not create a filesystem.
      Defaults to poudriere/ports/default.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#k"><b class="Fl" title="Fl" id="k">-k</b></a></dt>
  <dd class="It-tag">When used with <b class="Fl" title="Fl">-d</b>, only
      unregister the ports tree without removing the files.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#m"><b class="Fl" title="Fl" id="m">-m</b></a>
    <var class="Ar" title="Ar">method</var></dt>
  <dd class="It-tag">When used with <b class="Fl" title="Fl">-c</b>, specify
      which <var class="Ar" title="Ar">method</var> to use to create the ports
      tree. Could be portsnap, git, null, svn{,+http,+https,+file,+ssh}. The
      default is portsnap.
    <dl class="Bl-tag" style="margin-left: 13.80ex;">
      <dt class="It-tag" style="margin-left: -13.80ex;"><b class="Sy" title="Sy">null</b></dt>
      <dd class="It-tag">This option can be used to import an existing directory
          that already contains a manually managed ports tree. The path must be
          specified with <b class="Fl" title="Fl">-M</b>
          <var class="Ar" title="Ar">path</var>. The path will be null-mounted
          during builds.</dd>
    </dl>
  </dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">When combined with <b class="Fl" title="Fl">-l</b>, only
      display the name of the ports tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar" title="Ar">name</var> of the
      ports tree to use.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#q"><b class="Fl" title="Fl" id="q">-q</b></a></dt>
  <dd class="It-tag">When used with <b class="Fl" title="Fl">-l</b>, remove the
      header in the list view.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">Show more verbose output.</dd>
</dl>
<h2 class="Ss" title="Ss" id="testport"><a class="selflink" href="#testport">testport</a></h2>
The specified port will be tested for build and packaging problems. All missing
  dependencies will first be built in parallel.
  <code class="Ev" title="Ev">TRYBROKEN=yes</code> is automatically defined in
  the environment to test ports marked as
  <code class="Ev" title="Ev">BROKEN</code>.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;">[<span class="Op"><b class="Fl" title="Fl">-o</b></span>]
    <var class="Ar" title="Ar">origin</var></dt>
  <dd class="It-tag">Specifies an origin in the ports tree. See
      <a class="Sx" title="Sx" href="#FLAVORS">FLAVORS</a> for supported FLAVORS
      syntax.</dd>
</dl>
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">testport</b>
  command.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#B"><b class="Fl" title="Fl" id="B">-B</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specify which buildname to use. By default
      <var class="Ar" title="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This
      can be used to resume a previous build and use the same log and URL paths.
      Resuming a build will not retry built/failed/skipped/ignored
    packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Run make config for the given port.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#i"><b class="Fl" title="Fl" id="i">-i</b></a></dt>
  <dd class="It-tag">Interactive mode. Enter jail for interactive testing and
      automatically cleanup when done. A local
      <a class="Xr" title="Xr">pkg.conf(5)</a> repository configuration will be
      installed to
      <i class="Pa" title="Pa">LOCALBASE/etc/pkg/repos/local.conf</i> so that
      <a class="Xr" title="Xr">pkg(8)</a> can be used with any existing packages
      built for the jail. The <span class="Ux">FreeBSD</span> repository will be
      disabled by default.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#I"><b class="Fl" title="Fl" id="I">-I</b></a></dt>
  <dd class="It-tag">Advanced Interactive mode. Leaves jail running with port
      installed after test. When done with the jail you will need to manually
      shut it down:
    <div class="D1"><code class="Li">poudriere jail -k -j JAILNAME.</code></div>
    As with <b class="Fl" title="Fl">-i</b> this will install a
      <a class="Xr" title="Xr">pkg.conf(5)</a> file for
      <a class="Xr" title="Xr">pkg(8)</a> usage.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Runs only inside the jail named
      <var class="Ar" title="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#J"><b class="Fl" title="Fl" id="J">-J</b></a>
    <var class="Ar" title="Ar">number[:number]</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar" title="Ar">number</var> jobs will run in parallel for
      building the dependencies. The optional second
      <var class="Ar" title="Ar">number</var> is the number of jobs used for the
      steps before the build, they are more IO bound than CPU bound, so you may
      want to use a different number. The default pre-build value is 1.25 times
      the value of the build value.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#k"><b class="Fl" title="Fl" id="k">-k</b></a></dt>
  <dd class="It-tag">Do not consider failures as fatal. Find all failures.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Dry run. Show what would be done, but do not actually build
      or delete any packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#N"><b class="Fl" title="Fl" id="N">-N</b></a></dt>
  <dd class="It-tag">Do not build package repository or INDEX when build of
      dependencies is completed.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#P"><b class="Fl" title="Fl" id="P">-P</b></a></dt>
  <dd class="It-tag">Use custom prefix.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar" title="Ar">tree</var>
      to use.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#S"><b class="Fl" title="Fl" id="S">-S</b></a></dt>
  <dd class="It-tag">Don't recursively rebuild packages affected by other
      packages requiring incremental rebuild. This may result in broken packages
      if the ones they depend on are updated, are not ABI-compatible, and were
      not properly <b class="Sy" title="Sy">PORTREVISION</b> bumped.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#w"><b class="Fl" title="Fl" id="w">-w</b></a></dt>
  <dd class="It-tag">Save WRKDIR on build failure. The WRKDIR will be tarred up
      into <b class="Sy" title="Sy">${POUDRIERE_DATA}/wrkdirs</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for
      examples of how this is used.</dd>
</dl>
<h2 class="Ss" title="Ss" id="logclean"><a class="selflink" href="#logclean">logclean</a></h2>
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a></dt>
  <dd class="It-tag">Remove all logfiles matching the filter.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><var class="Ar" title="Ar">days</var></dt>
  <dd class="It-tag">How many days old of logfiles to keep matching the
    filter.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#N"><b class="Fl" title="Fl" id="N">-N</b></a>
    <var class="Ar" title="Ar">count</var></dt>
  <dd class="It-tag">How many logfiles to keep matching the filter per
      jail/tree/set combination.</dd>
</dl>
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar" title="Ar">name</var> of the
      jail to filter by.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#B"><b class="Fl" title="Fl" id="B">-B</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies which buildname to match on. May be a glob.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar" title="Ar">tree</var>
      to use. This can be specified multiple times to consider multiple
    trees.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#y"><b class="Fl" title="Fl" id="y">-y</b></a></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to filter builds by. Use
      <b class="Sy" title="Sy">0</b> to match on empty SET.</dd>
</dl>
<h2 class="Ss" title="Ss" id="distclean"><a class="selflink" href="#distclean">distclean</a></h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a></dt>
  <dd class="It-tag">Clean all ports in the tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      clean. Ports must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed. Multiple <b class="Fl" title="Fl">-f</b>
      <var class="Ar" title="Ar">file</var> arguments may be specified at
    once.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">distclean</b>
  command.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#J"><b class="Fl" title="Fl" id="J">-J</b></a>
    <var class="Ar" title="Ar">number</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar" title="Ar">number</var> jobs will run in parallel for
      gathering distfile information.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar" title="Ar">tree</var>
      to use. This can be specified multiple times to consider multiple
    tress.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#y"><b class="Fl" title="Fl" id="y">-y</b></a></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
</dl>
<h2 class="Ss" title="Ss" id="pkgclean"><a class="selflink" href="#pkgclean">pkgclean</a></h2>
This command is used to delete all packages not specified to build.
<div class="Pp"></div>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#A"><b class="Fl" title="Fl" id="A">-A</b></a></dt>
  <dd class="It-tag">Remove all packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a></dt>
  <dd class="It-tag">Keep all known ports in the tree.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      keep. Ports must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed. Multiple <b class="Fl" title="Fl">-f</b>
      <var class="Ar" title="Ar">file</var> arguments may be specified at
    once.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
Here are the options associated with the <b class="Cm" title="Cm">pkgclean</b>
  command. This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Jail to use for the packages to inspect.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#J"><b class="Fl" title="Fl" id="J">-J</b></a>
    <var class="Ar" title="Ar">number</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar" title="Ar">number</var> jobs will run in parallel for
      gathering package information.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#N"><b class="Fl" title="Fl" id="N">-N</b></a></dt>
  <dd class="It-tag">Do not build package repository or INDEX when done
      cleaning.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar" title="Ar">tree</var>
      to use.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#R"><b class="Fl" title="Fl" id="R">-R</b></a></dt>
  <dd class="It-tag">Also clean restricted packages.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#y"><b class="Fl" title="Fl" id="y">-y</b></a></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#v"><b class="Fl" title="Fl" id="v">-v</b></a></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">SET to use for the packages to inspect.</dd>
</dl>
<h2 class="Ss" title="Ss" id="options"><a class="selflink" href="#options">options</a></h2>
This command accepts the following parameters:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      configure. Ports must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a>
    <var class="Ar" title="Ar">architecture</var></dt>
  <dd class="It-tag">Specifies which
      <var class="Ar" title="Ar">architecture</var> of FreeBSD to use to show
      options. (Default: the one of jail
      <var class="Ar" title="Ar">jailname</var> )</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Use 'config' target, which will always show the dialog for
      the given ports.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#C"><b class="Fl" title="Fl" id="C">-C</b></a></dt>
  <dd class="It-tag">Use 'config-conditional' target, which will only bring up
      the dialog on new options for the given ports. (This is the default)</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">jailname</var></dt>
  <dd class="It-tag">If given, configure the options only for the given
    jail.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">portstree</var></dt>
  <dd class="It-tag">Run the configuration inside the given ports tree (by
      default uses default)</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#n"><b class="Fl" title="Fl" id="n">-n</b></a></dt>
  <dd class="It-tag">Do not be recursive</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#r"><b class="Fl" title="Fl" id="r">-r</b></a></dt>
  <dd class="It-tag">Remove port options instead of configuring them</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#s"><b class="Fl" title="Fl" id="s">-s</b></a></dt>
  <dd class="It-tag">Show port options instead of configuring them</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for
      examples of how this is used.</dd>
</dl>
<div class="Pp"></div>
The <b class="Cm" title="Cm">options</b> subcommand can also take the list of
  ports to configure through command line arguments instead of the using a file
  list.
<h2 class="Ss" title="Ss" id="queue"><a class="selflink" href="#queue">queue</a></h2>
This command takes a <b class="Nm" title="Nm">poudriere</b> command in argument.
<div class="Pp"></div>
There are no options associated with the <b class="Cm" title="Cm">queue</b>
  command.
<h2 class="Ss" title="Ss" id="status"><a class="selflink" href="#status">status</a></h2>
<b class="Nm" title="Nm">status</b> sorts by SETNAME, PORTSTREE, JAILNAME and
  then BUILDNAME.
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 16.20ex;">
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#a"><b class="Fl" title="Fl" id="a">-a</b></a></dt>
  <dd class="It-tag">Show all builds, not just latest. This implies
      <b class="Fl" title="Fl">-f</b>.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#b"><b class="Fl" title="Fl" id="b">-b</b></a></dt>
  <dd class="It-tag">Show details about what each builder for the matched builds
      are doing.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#B"><b class="Fl" title="Fl" id="B">-B</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies which buildname to match on. This supports shell
      globbing. Defaults to &quot;latest&quot;. Specifying this implies the
      <b class="Fl" title="Fl">-f</b> flag.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#c"><b class="Fl" title="Fl" id="c">-c</b></a></dt>
  <dd class="It-tag">Show a more compact output and do not include some
    columns.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#f"><b class="Fl" title="Fl" id="f">-f</b></a></dt>
  <dd class="It-tag">Show finished builds, not just currently running. This is
      implied by the <b class="Fl" title="Fl">-a</b>,
      <b class="Fl" title="Fl">-B</b> and <b class="Fl" title="Fl">-r</b>
    flags.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#H"><b class="Fl" title="Fl" id="H">-H</b></a></dt>
  <dd class="It-tag">Do not print headers and separate fields by a single tab
      instead of arbitrary white space.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#j"><b class="Fl" title="Fl" id="j">-j</b></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar" title="Ar">name</var> of the
      jail to filter by.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#l"><b class="Fl" title="Fl" id="l">-l</b></a></dt>
  <dd class="It-tag">Show logs instead of URL.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#p"><b class="Fl" title="Fl" id="p">-p</b></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd class="It-tag">This flag specifies which ports
      <var class="Ar" title="Ar">tree</var> to filter builds by.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#r"><b class="Fl" title="Fl" id="r">-r</b></a></dt>
  <dd class="It-tag">Show build results. This implies the
      <b class="Fl" title="Fl">-f</b> flag.</dd>
  <dt class="It-tag" style="margin-left: -16.20ex;"><a class="selflink" href="#z"><b class="Fl" title="Fl" id="z">-z</b></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to filter builds by. Use
      <b class="Sy" title="Sy">0</b> to match on empty SET.</dd>
</dl>
<h1 class="Sh" title="Sh" id="ENVIRONMENT"><a class="selflink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <b class="Nm" title="Nm">poudriere</b> command may use the following
  environment variable:
<dl class="Bl-tag" style="margin-left: 27.00ex;">
  <dt class="It-tag" style="margin-left: -27.00ex;"><b class="Sy" title="Sy">FETCH_BIND_ADDRESS</b></dt>
  <dd class="It-tag">The bind address used by
      <a class="Xr" title="Xr">fetch(1)</a> for
      <b class="Nm" title="Nm">jail</b>. See
      <a class="Xr" title="Xr">fetch(3)</a> for more details.</dd>
  <dt class="It-tag" style="margin-left: -27.00ex;"><b class="Sy" title="Sy">HTTP_PROXY
    FTP_PROXY</b></dt>
  <dd class="It-tag">The proxy configuration for
      <b class="Nm" title="Nm">ports</b> and <b class="Nm" title="Nm">jail</b>.
      See <a class="Xr" title="Xr">fetch(3)</a> for other supported proxy
      environment variables.</dd>
  <dt class="It-tag" style="margin-left: -27.00ex;"><b class="Sy" title="Sy">MAKEOBJDIRPREFIX</b></dt>
  <dd class="It-tag">Passes through for <b class="Nm" title="Nm">jail</b>
      builds.</dd>
  <dt class="It-tag" style="margin-left: -27.00ex;"><b class="Sy" title="Sy">POUDRIERE_ETC</b></dt>
  <dd class="It-tag">If specified, the path to poudriere's config directory.
      Defaults to <i class="Pa" title="Pa">/usr/local/etc</i>.</dd>
  <dt class="It-tag" style="margin-left: -27.00ex;"><b class="Sy" title="Sy">UMASK</b></dt>
  <dd class="It-tag">The umask for files created by
      <b class="Nm" title="Nm">poudriere</b>. Defaults to
      <b class="Sy" title="Sy">022.</b></dd>
</dl>
<h1 class="Sh" title="Sh" id="FILES"><a class="selflink" href="#FILES">FILES</a></h1>
<dl class="Bl-tag Bl-compact" style="margin-left: 55.80ex;">
  <dt class="It-tag" style="margin-left: -55.80ex;"><i class="Pa" title="Pa">POUDRIERE_ETC/poudriere.conf</i></dt>
  <dd class="It-tag">See self-documented
      <i class="Pa" title="Pa">/usr/local/etc/poudriere.conf.sample</i> for
      example.</dd>
  <dt class="It-tag" style="margin-left: -55.80ex;"><i class="Pa" title="Pa">POUDRIERE_ETC/poudriere.d/poudriere.conf</i></dt>
  <dd class="It-tag">The configuration can be stored in the poudriere.d
      directory as well.</dd>
  <dt class="It-tag" style="margin-left: -55.80ex;"><i class="Pa" title="Pa">POUDRIERE_ETC/poudriere.d</i></dt>
  <dd class="It-tag">This directory contains various configuration files for the
      different jails.</dd>
</dl>
<h1 class="Sh" title="Sh" id="EXIT_STATUS"><a class="selflink" href="#EXIT_STATUS">EXIT
  STATUS</a></h1>
The <b class="Nm" title="Nm">poudriere</b> utility exits&#x00A0;0 on success,
  and&#x00A0;&gt;0 if an error occurs.
<h1 class="Sh" title="Sh" id="EXAMPLES"><a class="selflink" href="#EXAMPLES">EXAMPLES</a></h1>
<h2 class="Ss" title="Ss" id="bulk_build_of_binary_packages"><a class="selflink" href="#bulk_build_of_binary_packages">bulk
  build of binary packages</a></h2>
This first example provides a guide on how to use
  <b class="Nm" title="Nm">poudriere</b> for bulk build packages.
<div class="Pp"></div>
[Prepare infrastructure]
<div class="Pp"></div>
First you have to create a jail, which will hold all the building infrastructure
  needs.
<div class="Pp"></div>
<div class="D1"><code class="Li">poudriere jail -c -v 8.2-RELEASE -a amd64 -j
  82amd64</code></div>
<div class="Pp"></div>
A jail will take approximately 3GB of space.
<div class="Pp"></div>
Of course you can use another version of <span class="Ux">FreeBSD</span>,
  regardless of what version you are running. amd64 users can choose i386 arch
  like in this example:
<div class="Pp"></div>
<div class="D1"><code class="Li">poudriere jail -c -v 8.1-RELEASE -a i386 -j
  81i386</code></div>
<div class="Pp"></div>
This command will fetch and install a minimal jail, small (~400MB) so you can
  create a lot of them. It will install the jail under the pool you have chosen,
  at poudriere/jailname.
<div class="Pp"></div>
You also need to have at least one ports tree to build packages from it, so let
  us take the default configuration by creating a ports tree.
<div class="Pp"></div>
<div class="D1"><code class="Li">poudriere ports -c</code></div>
<div class="Pp"></div>
A ports tree will take approximately 4GB of space.
<div class="Pp"></div>
[Specify a list of ports you want to build]
<div class="Pp"></div>
Create a flat text file in which you put the ports you want to see built by
  poudriere.
<div class="Pp"></div>
<div class="D1"><code class="Li">echo 'sysutils/screen' &gt;
  ~/pkglist</code></div>
<div class="D1"><code class="Li">echo 'editors/vim' &gt;&gt;
  ~/pkglist</code></div>
<div class="Pp"></div>
Any line starting with the hash sign will be treated as a comment.
<div class="Pp"></div>
[Launch the bulk build]
<div class="Pp"></div>
Now you can launch the bulk build. You can specify to build for only one
  arch/version ; by default it will make the bulk build on all the jails created
  by poudriere.
<div class="D1"><code class="Li">poudriere bulk -f ~/pkglist -j
  81i386</code></div>
<div class="Pp"></div>
[Find your packages]
<div class="Pp"></div>
Once the bulk build is over, you can meet your shiny new packages here:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/poudriere/data/packages/81i386</i></code></div>
<div class="Pp"></div>
with 81i386 as the name of the jail.
<h2 class="Ss" title="Ss" id="test_a_single_port"><a class="selflink" href="#test_a_single_port">test
  a single port</a></h2>
This second example show how to use <b class="Nm" title="Nm">poudriere</b> for a
  single port.
<div class="Pp"></div>
Let's take the example of building a single port;
<div class="Pp"></div>
<div class="D1"><code class="Li">poudriere testport -o category/port -j
  myjail</code></div>
<div class="Pp"></div>
all the tests will be done in myjail.
<div class="Pp"></div>
It starts the jail, then mount the ports tree (nullfs), then mounts the package
  dir (pourdriere/data/packages/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;),
  then it mounts the ~/ports-cvs/mybeautifulporttotest (nullfs) it builds all
  the dependencies (except runtime ones) and log it to
  poudriere/data/logs/testport/jailname/default/mybeautifulporttotest.log).
<div class="Pp"></div>
If packages for the dependencies already exists it will use them
<div class="Pp"></div>
When all the dependencies are built, packages for them are created so that next
  time it will be faster.
<div class="Pp"></div>
All the dependency phase is done with PREFIX == LOCALBASE.
<div class="Pp"></div>
After that it will build the port itself with LOCALBASE != PREFIX and log the
  build to
  poudriere/data/logs/testport/jailname/default/mybeautifulporttotest.log
<div class="Pp"></div>
It will try to: install it, create a package from it, deinstall it, check for
  cruft left behind and propose the line to add to pkg-plist if needed.
<div class="Pp"></div>
It is very easy to extend it so that we can easily add other tests if wanted.
<h1 class="Sh" title="Sh" id="FLAVORS"><a class="selflink" href="#FLAVORS">FLAVORS</a></h1>
<b class="Cm" title="Cm">bulk -a</b> will build all FLAVORS for each port.
  Otherwise <b class="Cm" title="Cm">bulk</b> and
  <b class="Cm" title="Cm">testport</b> use the following rules:
<ul class="Bl-bullet Bl-compact">
  <li class="It-bullet">A FLAVOR of <b class="Sy" title="Sy">bar</b> for port
      <i class="Pa" title="Pa">devel/foo</i> is specified as
      <b class="Sy" title="Sy">devel/foo@bar</b>.</li>
</ul>
<div class="Pp"></div>
If <var class="Va" title="Va">FLAVOR_DEFAULT_ALL</var> is not set, or is set to
  <b class="Sy" title="Sy">no</b> (the default), in
  <i class="Pa" title="Pa">poudriere.conf,</i> then:
<ul class="Bl-bullet Bl-compact">
  <li class="It-bullet">All FLAVORS for a port, without a specified FLAVOR, will
      be built using the FLAVOR <b class="Sy" title="Sy">all</b>:
      <b class="Sy" title="Sy">devel/foo@all</b>.</li>
  <li class="It-bullet">The first (default) FLAVOR for a port is built by not
      specifying a FLAVOR: <b class="Sy" title="Sy">devel/foo</b>.</li>
</ul>
<div class="Pp"></div>
If <var class="Va" title="Va">FLAVOR_DEFAULT_ALL</var> is set to
  <b class="Sy" title="Sy">yes</b> in
  <i class="Pa" title="Pa">poudriere.conf,</i> then:
<ul class="Bl-bullet Bl-compact">
  <li class="It-bullet">All FLAVORS for a port, without a specified FLAVOR, will
      be built: <b class="Sy" title="Sy">devel/foo</b>.</li>
  <li class="It-bullet">The first (default) FLAVOR for a port is built by
      specifying the FLAVOR <b class="Sy" title="Sy">-</b>:
      <b class="Sy" title="Sy">devel/foo@-</b></li>
</ul>
<h2 class="Ss" title="Ss" id="KNOWN_ISSUES"><a class="selflink" href="#KNOWN_ISSUES">KNOWN
  ISSUES</a></h2>
<ul class="Bl-bullet">
  <li class="It-bullet">An invalid FLAVOR for a port will cause an error during
      dependency calculation.</li>
  <li class="It-bullet">MOVED entries do not support a source FLAVOR, only a
      target one.</li>
</ul>
<h1 class="Sh" title="Sh" id="CUSTOMISATION"><a class="selflink" href="#CUSTOMISATION">CUSTOMISATION</a></h1>
For bulk building, you can customize binary packages produced by
  <b class="Nm" title="Nm">poudriere</b> by changing build options port by port,
  and you can also specify building directives in a make.conf file.
<h2 class="Ss" title="Ss" id="Custom_build_options"><a class="selflink" href="#Custom_build_options">Custom
  build options</a></h2>
Before building a package, <b class="Nm" title="Nm">poudriere</b> can mount a
  directory containing option files if available.
  <b class="Nm" title="Nm">poudriere</b> will check for any of these directories
  in this order:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-options</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/options</i></code></div>
<div class="Pp"></div>
If a directory with this name exists, it is null-mounted into the
  <i class="Pa" title="Pa">/var/db/ports/</i> directory of the jail, thus
  allowing to build package with custom OPTIONS.
<div class="Pp"></div>
The <b class="Cm" title="Cm">options</b> subcommand can be used to easily
  configure options in the correct directory.
<div class="Pp"></div>
This directory has the usual layout for options: it contains one directory per
  port (the name of the port) containing an 'options' file with lines similar
  to:
<div class="Pp"></div>
<div class="D1"><code class="Li">WITH_FOO=true</code></div>
<div class="D1"><code class="Li">WITHOUT_BAR=true</code></div>
<div class="Pp"></div>
As a starter, you may want to copy an existing
  <i class="Pa" title="Pa">/var/db/ports/</i> to
  <i class="Pa" title="Pa">/usr/local/etc/poudriere.d/options</i>.
<h2 class="Ss" title="Ss" id="Blacklist_ports"><a class="selflink" href="#Blacklist_ports">Blacklist
  ports</a></h2>
You can also specify a blacklist which will disallow the lists port origins from
  building on the matched jail. Any of the following are allowed and will all be
  used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-blacklist</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-blacklist</i></code></div>
<div class="Pp"></div>
If QEMU is being used then a special qemu blacklist is also loaded.
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/qemu-blacklist</i></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_poudriere.conf"><a class="selflink" href="#Create_optional_poudriere.conf">Create
  optional poudriere.conf</a></h2>
You can also specify an optional poudriere.conf that is pulled in depending on
  the build. Any of the following are allowed and will all be used in the order
  shown:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-poudriere.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</i></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_make.conf"><a class="selflink" href="#Create_optional_make.conf">Create
  optional make.conf</a></h2>
You can also specify a global make.conf which will be used for all the jails.
  Any of the following are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-make.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-make.conf</i></code></div>
The
  <i class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/</i>
  directory may contain any of the above patterns as well.
<h2 class="Ss" title="Ss" id="Create_optional_src.conf"><a class="selflink" href="#Create_optional_src.conf">Create
  optional src.conf</a></h2>
You can also specify a global src.conf which will be used for building jails
  with the <b class="Cm" title="Cm">jail -c</b> subcommand. Any of the following
  are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/src.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src.conf</i></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_src-env.conf"><a class="selflink" href="#Create_optional_src-env.conf">Create
  optional src-env.conf</a></h2>
You can also specify a global src-env.conf which will be used for building jails
  with the <b class="Cm" title="Cm">jail -c</b> subcommand. Any of the following
  are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/src-env.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src-env.conf</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src-env.conf</i></code></div>
<h2 class="Ss" title="Ss" id="Hooks"><a class="selflink" href="#Hooks">Hooks</a></h2>
Hook scripts may be loaded in any of the following paths:
<div class="Pp"></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/&lt;hook&gt;.sh</i></code></div>
<div class="D1"><code class="Li"><i class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/&lt;hook&gt;.sh</i></code></div>
<div class="Pp"></div>
For specific hook documentation see:
  <a class="Lk" title="Lk" href="https://github.com/freebsd/poudriere/wiki/hooks">https://github.com/freebsd/poudriere/wiki/hooks</a>
<h1 class="Sh" title="Sh" id="CAVEATS"><a class="selflink" href="#CAVEATS">CAVEATS</a></h1>
<h2 class="Ss" title="Ss" id="Jailname"><a class="selflink" href="#Jailname">Jailname</a></h2>
<b class="Fl" title="Fl">-j</b>, <b class="Fl" title="Fl">-z</b> and
  <b class="Fl" title="Fl">-p</b> are all used in the name of the jail.
<div class="Pp"></div>
Be careful to respect the names supported by jail(8):
<div class="Pp"></div>
<div class="Bd" style="margin-left: 0.00ex;">
<pre class="Li">
    &quot;This is an arbitrary string that identifies a jail (except it 
     may not contain a '.')&quot;
</pre>
</div>
<div class="Pp"></div>
Be also careful to not begin the name of the jail by a number if you are not in
  -stable or current:
<div class="Pp"></div>
<a class="Lk" title="Lk" href="http://svn.freebsd.org/viewvc/base?view=revision&amp;revision=209820">http://svn.freebsd.org/viewvc/base?view=revision&amp;revision=209820</a>
<h1 class="Sh" title="Sh" id="BUGS"><a class="selflink" href="#BUGS">BUGS</a></h1>
In case of bugs, feel free to file a report:
<div class="Pp"></div>
<a class="Lk" title="Lk" href="https://github.com/freebsd/poudriere/issues">https://github.com/freebsd/poudriere/issues</a>
<h1 class="Sh" title="Sh" id="AUTHORS"><a class="selflink" href="#AUTHORS">AUTHORS</a></h1>
<span class="An" title="An">Baptiste Daroussin</span>
  &#x27E8;bapt@FreeBSD.org&#x27E9;
<br/>
<span class="An" title="An">Bryan Drewery</span>
  &#x27E8;bdrewery@FreeBSD.org&#x27E9;</div>
<table class="foot">
  <tr>
    <td class="foot-date">December 13, 2017</td>
    <td class="foot-os">FreeBSD 12.0-CURRENT</td>
  </tr>
</table>
