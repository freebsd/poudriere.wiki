### This page is auto-generated from src/bin/poudriere.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" id="NAME">NAME</h1>
<b class="Nm">poudriere</b> &#8212; <span class="Nd">bulk package builder and
  port tester</span>
<h1 class="Sh" id="SYNOPSIS">SYNOPSIS</h1>
<table class="Nm">
  <colgroup>
    <col style="width: 9.00ex;"/>
    <col/>
  </colgroup>
  <tr>
    <td><b class="Nm">poudriere</b></td>
    <td><b class="Cm">command</b> <b class="Cm">subcommand</b>
      [<span class="Op"><var class="Ar">options</var></span>]</td>
  </tr>
</table>
<h1 class="Sh" id="DESCRIPTION">DESCRIPTION</h1>
The <b class="Nm">poudriere</b> tool is used to build packages from the ports
  tree. It can also be used to test a single port.
<h1 class="Sh" id="GLOBAL_OPTIONS">GLOBAL OPTIONS</h1>
<b class="Nm">poudriere</b> accepts a global option:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-e</b>
    <var class="Ar">etcdir</var></dt>
  <dd class="It-tag">Path to the directory where poudriere will find its
      configuration data. See <a class="Sx" href="#FILES">FILES</a> and
      <a class="Sx" href="#ENVIRONMENT">ENVIRONMENT</a> for more
    information.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-A</b></dt>
  <dd class="It-tag">Force color support, even if not in a TTY.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-N</b></dt>
  <dd class="It-tag">Disable color support.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
</dl>
<h1 class="Sh" id="COMMANDS">COMMANDS</h1>
The first argument to <b class="Nm">poudriere</b> must be a
  <b class="Cm">command</b> from the following list:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;">bulk</dt>
  <dd class="It-tag">This command makes a ready-to-export package tree, and
      fills it with binary packages built from a given list of ports. During the
      build, hit ^T to send <code class="Dv">SIGINFO</code> and get stats and
      progress back.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">jail</dt>
  <dd class="It-tag">This command allows you to manage the jails used by
      <b class="Nm">poudriere</b> which are building environments differing by
      OS version and architecture.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">ports</dt>
  <dd class="It-tag">This command allows you to manage different portstrees
      which will be used by <b class="Nm">poudriere</b> (create, update and
      delete portstrees).</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">testport</dt>
  <dd class="It-tag">This command, mainly targeted at ports developers, launches
      a test on a given port (useful before submitting/committing a port).</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">options</dt>
  <dd class="It-tag">This command allows to configure the options for a given
      port</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">logclean</dt>
  <dd class="It-tag">This command will cleanup old logfiles</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">distclean</dt>
  <dd class="It-tag">This command will cleanup old distfiles</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">pkgclean</dt>
  <dd class="It-tag">This command will cleanup old and unwanted packages</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">queue</dt>
  <dd class="It-tag">This command allows a non-root user to queue
      <b class="Nm">poudriere</b> commands. It is currently
      <b class="Sy">EXPERIMENTAL</b>. Using it requires starting
      <b class="Sy">poudriered</b> via the provided rc script.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">status</dt>
  <dd class="It-tag">This command shows status of current and previous
    builds</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">version</dt>
  <dd class="It-tag">Show version of poudriere.</dd>
</dl>
<h1 class="Sh" id="SUBCOMMANDS">SUBCOMMANDS</h1>
Here are the list of subcommands and associated options supported by
  <b class="Nm">poudriere</b>, sorted by <b class="Cm">command</b> order.
<h2 class="Ss" id="bulk">bulk</h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-a</b></dt>
  <dd class="It-tag">Build all ports in the tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b>
    <var class="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      build. Ports must be specified in the form
      <var class="Ar">category/port</var> and shell-style comments are allowed.
      Multiple <b class="Fl">-f</b> <var class="Ar">file</var> arguments may be
      specified at once.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
See <a class="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> to know how to build
  binary packages with options that differs from defaults.
<div class="Pp"></div>
Here are the options associated with the <b class="Cm">bulk</b> command.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-B</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specify which buildname to use. By default
      <var class="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This can be used
      to resume a previous build and use the same log and URL paths. Resuming a
      build will not retry built/failed/skipped/ignored packages.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Clean <i class="Em">all</i> previously built packages and
      logs.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-C</b></dt>
  <dd class="It-tag">Clean only the packages specified on the command line or in
      in the file given in <b class="Fl">-f</b> <var class="Ar">file</var></dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-F</b></dt>
  <dd class="It-tag">Only fetch from original MASTER_SITES. Skip FreeBSD
      mirrors.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Run the bulk build on the jail named
      <var class="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-J</b>
    <var class="Ar">number[:number]</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar">number</var> jobs will run in parallel for a bulk build.
      The optional second <var class="Ar">number</var> is the number of jobs
      used for the steps before the build, they are more IO bound than CPU
      bound, so you may want to use a different number. The default pre-build
      value is 1.25 times the value of the build value.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-i</b></dt>
  <dd class="It-tag">Interactive mode. Enter jail for interactive testing and
      automatically cleanup when done. A local <a class="Xr">pkg.conf(5)</a>
      repository configuration will be installed to
      <i class="Pa">LOCALBASE/etc/pkg/repos/local.conf</i> so that
      <a class="Xr">pkg(8)</a> can be used with any existing packages built for
      the jail. The FreeBSD repository will be disabled by default.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-I</b></dt>
  <dd class="It-tag">Advanced Interactive mode. Leaves jail running with ports
      installed after test. When done with the jail you will need to manually
      shut it down:
    <div class="D1"><code class="Li">poudriere jail -k -j JAILNAME.</code></div>
    As with <b class="Fl">-i</b> this will install a
      <a class="Xr">pkg.conf(5)</a> file for <a class="Xr">pkg(8)</a>
    usage.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">Dry run. Show what would be done, but do not actually build
      or delete any packages.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-N</b></dt>
  <dd class="It-tag">Do not build package repository or INDEX when build is
      completed.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">This flag specifies on which ports
      <var class="Ar">tree</var> the bulk build will be done.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-R</b></dt>
  <dd class="It-tag">Clean RESTRICTED packages after building.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-s</b></dt>
  <dd class="It-tag">Skip incremental rebuild and sanity checks. Sanity tests
      are made to check if the ports exists, does not have an increased version
      number, packaged dependencies match, pkgname matches, if the compiled
      options match the current options from the <i class="Pa">make.conf</i>
      files and <i class="Pa">/usr/local/etc/poudriere.d/options</i>, and that
      its own dependencies did not require rebuild as well.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-S</b></dt>
  <dd class="It-tag">Don't recursively rebuild packages affected by other
      packages requiring incremental rebuild. This is a subset of
      <b class="Fl">-s</b>. This may result in broken packages if the ones they
      depend on are updated and are not ABI-compatible.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-t</b></dt>
  <dd class="It-tag">Add some testing to the specified ports. Add
      <b class="Fl">-r</b> to recursively test all port dependencies as well.
      Currently uninstalls the port, and disable parallel jobs for make. When
      used with <b class="Fl">-a</b> then <b class="Fl">-rk</b> are
    implied.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-r</b></dt>
  <dd class="It-tag">Recursively test all dependencies as well. This flag is
      automatically set when using <b class="Fl">-at</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-k</b></dt>
  <dd class="It-tag">When using <b class="Fl">-t</b> do not consider failures as
      fatal. Do not skip dependent ports on findings. This flag is automatically
      set when using <b class="Fl">-at</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-T</b></dt>
  <dd class="It-tag">Try building BROKEN ports by defining TRYBROKEN for the
      build.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-w</b></dt>
  <dd class="It-tag">Save WRKDIR on build failure. The WRKDIR will be tarred up
      into <b class="Sy">${POUDRIERE_DATA}/wrkdirs</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for examples of how
      this is used.</dd>
</dl>
<h2 class="Ss" id="jail">jail</h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Creates a jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-d</b></dt>
  <dd class="It-tag">Deletes a jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-i</b></dt>
  <dd class="It-tag">Show information about a jail. See also
      <b class="Cm">status</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-l</b></dt>
  <dd class="It-tag">List all poudriere jails.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">When combined with <b class="Fl">-l</b>, only display jail
      name.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-s</b></dt>
  <dd class="It-tag">Starts a jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-k</b></dt>
  <dd class="It-tag">Kills a jail (stops it).</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-r</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Rename a jail to <var class="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-u</b></dt>
  <dd class="It-tag">Update a jail.</dd>
</dl>
<div class="Pp"></div>
Except for <b class="Fl">-l</b>, all of the subcommands require the
  <b class="Fl">-j</b> option (see below).
<div class="Pp"></div>
Here are the options associated with the <b class="Cm">jail</b> command.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-b</b></dt>
  <dd class="It-tag">Build the source provided with the -m src=PATH option.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-J</b>
    <var class="Ar">number</var></dt>
  <dd class="It-tag">The <var class="Ar">number</var> of make jobs will run in
      parallel for buildworld. Defaults to the number of CPUs reported by:
      sysctl hw.ncpu.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-q</b></dt>
  <dd class="It-tag">Remove the header when <b class="Fl">-l</b> is the
      specified mandatory option. Otherwise, it has no effect.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar">name</var> of the jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b>
    <var class="Ar">version</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar">version</var> of FreeBSD to
      use in the jail. If you are using method ftp then the
      <var class="Ar">version</var> should in the form of: 9.0-RELEASE. If you
      are using method of svn then the <var class="Ar">version</var> should be
      in the form of git or svn branches: stable/9 or head for CURRENT. Other
      methods only use the value for display.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-a</b>
    <var class="Ar">architecture</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar">architecture</var> of
      FreeBSD to use in the jail. (Default: same as host)</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-m</b>
    <var class="Ar">method</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar">method</var> to use to
      create the jail. (default: <b class="Sy">http</b>)
    <div class="Pp"></div>
    Pre-built distribution options:
    <dl class="Bl-tag" style="margin-left: 13.00ex;">
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">allbsd</b></dt>
      <dd class="It-tag">Use
          <a class="Lk" href="http://www.allbsd.org.">http://www.allbsd.org.</a></dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">ftp</b>
        <b class="Sy">http</b></dt>
      <dd class="It-tag">Fetch from configured <b class="Sy">FREEBSD_HOST</b>
          variable from <i class="Pa">poudriere.conf</i>.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">ftp-archive</b></dt>
      <dd class="It-tag">Fetch from
          <a class="Lk" href="http://ftp-archive.freebsd.org.">http://ftp-archive.freebsd.org.</a></dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">null</b></dt>
      <dd class="It-tag">This option can be used to import an existing directory
          that already contains an installed system. The path must be specified
          with <b class="Fl">-M</b> <var class="Ar">path</var>. It is expected
          that this directory be installed to with the following:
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
          the time of running <b class="Nm">jail</b>. Deleting the jail will
          attempt to revert any files changed by poudriere.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">src=PATH</b></dt>
      <dd class="It-tag">Install from the given src directory at
          <b class="Sy">PATH</b>. This directory will not be built from. It is
          expected that it is already built and maps to a corresponding
          <i class="Pa">/usr/obj</i> directory.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">tar=PATH</b></dt>
      <dd class="It-tag">Install from the tarball at the given
          <b class="Sy">PATH</b>. Note that this method requires the tarball
          contains the <i class="Pa">/usr/src</i> files as well if you plan to
          build any port containing modules.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">url=PATH</b></dt>
      <dd class="It-tag">Fetch from given <b class="Sy">PATH</b>. Any URL
          supported by <a class="Xr">fetch(1)</a> can be used. For example:
        <div class="D1"><code class="Li">url=file:///mirror/10.0</code></div>
      </dd>
    </dl>
    <div class="Pp"></div>
    Build from source options:
    <dl class="Bl-tag" style="margin-left: 13.00ex;">
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">git</b>
        <b class="Sy">git+http</b> <b class="Sy">git+https</b>
        <b class="Sy">git+ssh</b></dt>
      <dd class="It-tag">Will use git, the -v flag to set the branch name and
          the <b class="Sy">GIT_BASEURL</b> variable in
          <i class="Pa">poudriere.conf</i>.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">src=PATH</b></dt>
      <dd class="It-tag">With the <b class="Fl">-b</b> flag, the src tree will
          be copied into the jail and built.</dd>
      <dt class="It-tag" style="margin-left: -13.00ex;"><b class="Sy">svn</b>
        <b class="Sy">svn+file</b> <b class="Sy">svn+http</b>
        <b class="Sy">svn+https</b></dt>
      <dd class="It-tag">Will use SVN and the <b class="Sy">SVN_HOST</b>
          variable in <i class="Pa">poudriere.conf</i>.</dd>
    </dl>
  </dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b>
    <var class="Ar">filesystem</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar">filesystem</var> name
      (${ZPOOL}/jails/filesystem).</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-K</b>
    <var class="Ar">kernelname</var></dt>
  <dd class="It-tag">Install the jail with a kernel. If the
      <var class="Ar">kernelname</var> is an empty string GENERIC will be used.
      If installing from ftp then the default kernel will be installed what ever
      the <var class="Ar">kernelname</var> value is.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-M</b>
    <var class="Ar">mountpoint</var></dt>
  <dd class="It-tag">Gives an alternative <var class="Ar">mountpoint</var> when
      creating jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">This specifies which port tree to start/stop the jail
    with.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-P</b>
    <var class="Ar">patch</var></dt>
  <dd class="It-tag">Apply the specified <var class="Ar">patch</var> to the
      source tree before building the jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-S</b>
    <var class="Ar">srcpath</var></dt>
  <dd class="It-tag">Use the specified <var class="Ar">srcpath</var> as the
      FreeBSD source tree mounted inside the jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-t</b>
    <var class="Ar">version</var></dt>
  <dd class="It-tag">instead of upgrading to the latest security fix of the jail
      version, you can jump to the new specified
    <var class="Ar">version</var>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to start/stop the jail with.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-x</b></dt>
  <dd class="It-tag">Build the native-xtools target using the host's
      <i class="Pa">/usr/src</i> tree and copy this into the jail. The use of
      <i class="Pa">/usr/src</i> is due to a bug in the native-xtools build
      which does not allow it to be built from the jail's own source. Used
      exclusively for cross building a ports set, typically via qemu-user
    tools.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-D</b></dt>
  <dd class="It-tag">When creating the jail from a git checkout, clone it with
      the full history instead of a --depth=1.</dd>
</dl>
<h2 class="Ss" id="ports">ports</h2>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Creates a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-d</b></dt>
  <dd class="It-tag">Deletes a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-l</b></dt>
  <dd class="It-tag">List all available ports trees.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-u</b></dt>
  <dd class="It-tag">Update a ports tree.</dd>
</dl>
<div class="Pp"></div>
Except for <b class="Fl">-l</b>, all of the subcommands require the
  <b class="Fl">-p</b> switch (see below).
<div class="Pp"></div>
Here are the options associated with the <b class="Cm">ports</b> command.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-B</b>
    <var class="Ar">branch</var></dt>
  <dd class="It-tag">Specifies which <var class="Ar">branch</var> to checkout
      when using the <b class="Sy">svn</b> or <b class="Sy">git</b> methods.
      (Default: head/master)</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-F</b></dt>
  <dd class="It-tag">When used with <b class="Fl">-c</b>, only create the needed
      file systems (for ZFS) and directories, but do not populate them.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-M</b>
    <var class="Ar">mountpoint</var></dt>
  <dd class="It-tag">Path to the source of a ports tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b>
    <var class="Ar">filesystem</var></dt>
  <dd class="It-tag">The name of the <var class="Ar">filesystem</var> to create
      for the ports tree. If 'none' then do not create a filesystem. Defaults to
      poudriere/ports/default.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-k</b></dt>
  <dd class="It-tag">When used with <b class="Fl">-d</b>, only unregister the
      ports tree without removing the files.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-m</b>
    <var class="Ar">method</var></dt>
  <dd class="It-tag">When used with <b class="Fl">-c</b>, specify which
      <var class="Ar">method</var> to use to create the ports tree. Could be
      portsnap, git, none, svn{,+http,+https,+file,+ssh}. The default is
      portsnap.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">When combined with <b class="Fl">-l</b>, only display the
      name of the ports tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar">name</var> of the ports tree
      to use.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-q</b></dt>
  <dd class="It-tag">When used with <b class="Fl">-l</b>, remove the header in
      the list view.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">Show more verbose output.</dd>
</dl>
<h2 class="Ss" id="testport">testport</h2>
The specified port will be tested for build and packaging problems. All missing
  dependencies will first be built in parallel.
  <code class="Ev">TRYBROKEN=yes</code> is automatically defined in the
  environment to test ports marked as <code class="Ev">BROKEN</code>.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-</b>[<span class="Op">o</span>]
    <var class="Ar">origin</var></dt>
  <dd class="It-tag">Specifies an origin in the ports tree</dd>
</dl>
<div class="Pp"></div>
Here are the options associated with the <b class="Cm">testport</b> command.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-B</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specify which buildname to use. By default
      <var class="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This can be used
      to resume a previous build and use the same log and URL paths. Resuming a
      build will not retry built/failed/skipped/ignored packages.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Run make config for the given port.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-i</b></dt>
  <dd class="It-tag">Interactive mode. Enter jail for interactive testing and
      automatically cleanup when done. A local <a class="Xr">pkg.conf(5)</a>
      repository configuration will be installed to
      <i class="Pa">LOCALBASE/etc/pkg/repos/local.conf</i> so that
      <a class="Xr">pkg(8)</a> can be used with any existing packages built for
      the jail. The FreeBSD repository will be disabled by default.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-I</b></dt>
  <dd class="It-tag">Advanced Interactive mode. Leaves jail running with port
      installed after test. When done with the jail you will need to manually
      shut it down:
    <div class="D1"><code class="Li">poudriere jail -k -j JAILNAME.</code></div>
    As with <b class="Fl">-i</b> this will install a
      <a class="Xr">pkg.conf(5)</a> file for <a class="Xr">pkg(8)</a>
    usage.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Runs only inside the jail named
    <var class="Ar">name</var>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-J</b>
    <var class="Ar">number[:number]</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar">number</var> jobs will run in parallel for building the
      dependencies. The optional second <var class="Ar">number</var> is the
      number of jobs used for the steps before the build, they are more IO bound
      than CPU bound, so you may want to use a different number. The default
      pre-build value is 1.25 times the value of the build value.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-k</b></dt>
  <dd class="It-tag">Do not consider failures as fatal. Find all failures.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-P</b></dt>
  <dd class="It-tag">Use custom prefix.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-N</b></dt>
  <dd class="It-tag">Do not build package repository or INDEX when build of
      dependencies is completed.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar">tree</var> to
    use.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-s</b></dt>
  <dd class="It-tag">Skip incremental rebuild and sanity checks. Sanity tests
      are made to check if the ports exists, does not have an increased version
      number, packaged dependencies match, pkgname matches, if the compiled
      options match the current options from the <i class="Pa">make.conf</i>
      files and <i class="Pa">/usr/local/etc/poudriere.d/options</i>, and that
      its own dependencies did not require rebuild as well.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-S</b></dt>
  <dd class="It-tag">Don't recursively rebuild packages affected by other
      packages requiring incremental rebuild. This is a subset of
      <b class="Fl">-s</b>. This may result in broken packages if the ones they
      depend on are updated and are not ABI-compatible.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-w</b></dt>
  <dd class="It-tag">Save WRKDIR on build failure. The WRKDIR will be tarred up
      into <b class="Sy">${POUDRIERE_DATA}/wrkdirs</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for examples of how
      this is used.</dd>
</dl>
<h2 class="Ss" id="logclean">logclean</h2>
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-a</b></dt>
  <dd class="It-tag">Remove all logfiles matching the filter.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><var class="Ar">days</var></dt>
  <dd class="It-tag">How many days old of logfiles to keep matching the
    filter.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-N</b>
    <var class="Ar">count</var></dt>
  <dd class="It-tag">How many logfiles to keep matching the filter per
      jail/tree/set combination.</dd>
</dl>
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar">tree</var> to use.
      This can be specified multiple times to consider multiple tress.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-y</b></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
</dl>
<h2 class="Ss" id="distclean">distclean</h2>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-J</b>
    <var class="Ar">number</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar">number</var> jobs will run in parallel for gathering
      distfile information.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar">tree</var> to use.
      This can be specified multiple times to consider multiple tress.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-y</b></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
</dl>
<h2 class="Ss" id="pkgclean">pkgclean</h2>
This command is used to delete all packages not specified to build.
<div class="Pp"></div>
These subcommands are mutually exclusive.
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-A</b></dt>
  <dd class="It-tag">Remove all packages.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-a</b></dt>
  <dd class="It-tag">Keep all known ports in the tree.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b>
    <var class="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      keep. Ports must be specified in the form
      <var class="Ar">category/port</var> and shell-style comments are allowed.
      Multiple <b class="Fl">-f</b> <var class="Ar">file</var> arguments may be
      specified at once.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
Here are the options associated with the <b class="Cm">pkgclean</b> command.
  This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Jail to use for the packages to inspect.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-J</b>
    <var class="Ar">number</var></dt>
  <dd class="It-tag">This argument specifies how many
      <var class="Ar">number</var> jobs will run in parallel for gathering
      package information.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">Dry run, do not actually delete anything.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-N</b></dt>
  <dd class="It-tag">Do not build package repository or INDEX when done
      cleaning.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">Specifies which ports <var class="Ar">tree</var> to
    use.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-R</b></dt>
  <dd class="It-tag">Also clean restricted packages.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-y</b></dt>
  <dd class="It-tag">Assume yes, do not confirm and just delete the files.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-v</b></dt>
  <dd class="It-tag">This will show more information during the build. Specify
      twice to enable debug output.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">SET to use for the packages to inspect.</dd>
</dl>
<h2 class="Ss" id="options">options</h2>
This command accepts the following parameters:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b>
    <var class="Ar">file</var></dt>
  <dd class="It-tag">Absolute path to a file which contains the list of ports to
      configure. Ports must be specified in the form
      <var class="Ar">category/port</var> and shell-style comments are
    allowed.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;">cat/port cat/port2 ...</dt>
  <dd class="It-tag">A list of ports can be specified directly.</dd>
</dl>
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Use 'config' target, which will always show the dialog for
      the given ports.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-C</b></dt>
  <dd class="It-tag">Use 'config-conditional' target, which will only bring up
      the dialog on new options for the given ports. (This is the default)</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">jailname</var></dt>
  <dd class="It-tag">If given, configure the options only for the given
    jail.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">portstree</var></dt>
  <dd class="It-tag">Run the configuration inside the given ports tree (by
      default uses default)</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-n</b></dt>
  <dd class="It-tag">Do not be recursive</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-r</b></dt>
  <dd class="It-tag">Remove port options instead of configuring them</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-s</b></dt>
  <dd class="It-tag">Show port options instead of configuring them</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to use for the build. See
      <a class="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> for examples of how
      this is used.</dd>
</dl>
<div class="Pp"></div>
The <b class="Cm">options</b> subcommand can also take the list of ports to
  configure through command line arguments instead of the using a file list.
<h2 class="Ss" id="queue">queue</h2>
This command takes a <b class="Nm">poudriere</b> command in argument.
<div class="Pp"></div>
There are no options associated with the <b class="Cm">queue</b> command.
<h2 class="Ss" id="status">status</h2>
<b class="Nm">status</b> sorts by SETNAME, PORTSTREE, JAILNAME and then
  BUILDNAME.
<div class="Pp"></div>
This command accepts the following options:
<dl class="Bl-tag" style="margin-left: 11.00ex;">
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-a</b></dt>
  <dd class="It-tag">Show all builds, not just latest. This implies
      <b class="Fl">-f</b>.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-b</b></dt>
  <dd class="It-tag">Show details about what each builder for the matched builds
      are doing.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-B</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specifies which buildname to match on. This supports shell
      globbing. Defaults to &quot;latest&quot;. Specifying this implies the
      <b class="Fl">-f</b> flag.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-c</b></dt>
  <dd class="It-tag">Show a more compact output and do not include some
    columns.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-f</b></dt>
  <dd class="It-tag">Show finished builds, not just currently running. This is
      implied by the <b class="Fl">-a</b>, <b class="Fl">-B</b> and
      <b class="Fl">-r</b> flags.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-H</b></dt>
  <dd class="It-tag">Do not print headers and separate fields by a single tab
      instead of arbitrary white space.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-j</b>
    <var class="Ar">name</var></dt>
  <dd class="It-tag">Specifies the <var class="Ar">name</var> of the jail to
      filter by.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-l</b></dt>
  <dd class="It-tag">Show logs instead of URL.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-p</b>
    <var class="Ar">tree</var></dt>
  <dd class="It-tag">This flag specifies which ports <var class="Ar">tree</var>
      to filter builds by.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-r</b></dt>
  <dd class="It-tag">Show build results. This implies the <b class="Fl">-f</b>
      flag.</dd>
  <dt class="It-tag" style="margin-left: -11.00ex;"><b class="Fl">-z</b>
    <var class="Ar">set</var></dt>
  <dd class="It-tag">This specifies which SET to filter builds by. Use
      <b class="Sy">0</b> to match on empty SET.</dd>
</dl>
<h1 class="Sh" id="ENVIRONMENT">ENVIRONMENT</h1>
The <b class="Nm">poudriere</b> command may use the following environment
  variable:
<dl class="Bl-tag" style="margin-left: 13.00ex;">
  <dt class="It-tag" style="margin-left: -13.00ex;"><i class="Pa">POUDRIERE_ETC</i></dt>
  <dd class="It-tag">If specified, the path to poudriere's config directory.
      Defaults to /usr/local/etc.</dd>
</dl>
<h1 class="Sh" id="FILES">FILES</h1>
<dl class="Bl-tag" style="margin-left: 44.00ex;">
  <dt class="It-tag" style="margin-left: -44.00ex;"><i class="Pa">POUDRIERE_ETC/poudriere.conf</i></dt>
  <dd class="It-tag">See self-documented
      <var class="Ar">/usr/local/etc/poudriere.conf.sample</var> for
    example.</dd>
  <dt class="It-tag" style="margin-left: -44.00ex;"><i class="Pa">POUDRIERE_ETC/poudriere.d/poudriere.conf</i></dt>
  <dd class="It-tag">The configuration can be stored in the poudriere.d
      directory as well.</dd>
  <dt class="It-tag" style="margin-left: -44.00ex;"><i class="Pa">POUDRIERE_ETC/poudriere.d</i></dt>
  <dd class="It-tag">This directory contains various configuration files for the
      different jails.</dd>
</dl>
<h1 class="Sh" id="EXIT_STATUS">EXIT STATUS</h1>
The <b class="Nm">poudriere</b> utility exits&#160;0 on success, and&#160;&gt;0
  if an error occurs.
<h1 class="Sh" id="EXAMPLES">EXAMPLES</h1>
<h2 class="Ss" id="bulk_build_of_binary_packages">bulk build of binary
  packages</h2>
This first example provides a guide on how to use <b class="Nm">poudriere</b>
  for bulk build packages.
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
Of course you can use another version of FreeBSD, regarless on what version you
  are running. amd64 users can choose i386 arch like in this example:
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
<div class="D1"><code class="Li">/usr/local/poudriere/data/packages/81i386</code></div>
<div class="Pp"></div>
with 81i386 as the name of the jail.
<h2 class="Ss" id="test_a_single_port">test a single port</h2>
This second example show how to use <b class="Nm">poudriere</b> for a single
  port.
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
<h1 class="Sh" id="CUSTOMISATION">CUSTOMISATION</h1>
For bulk building, you can customize binary packages produced by
  <b class="Nm">poudriere</b> by changing build options port by port, and you
  can also specify building directives in a make.conf file.
<h2 class="Ss" id="Custom_build_options">Custom build options</h2>
Before building a package, <b class="Nm">poudriere</b> can mount a directory
  containing option files if available. <b class="Nm">poudriere</b> will check
  for any of these directories in this order:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;tree&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-options</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/options</code></div>
<div class="Pp"></div>
If a directory with this name exists, it is null-mounted into the /var/db/ports/
  directory of the jail, thus allowing to build package with custom OPTIONS.
<div class="Pp"></div>
The <b class="Cm">options</b> subcommand can be used to easily configure options
  in the correct directory.
<div class="Pp"></div>
This directory has the usual layout for options: it contains one directory per
  port (the name of the port) containing an 'options' file with lines similar
  to:
<div class="Pp"></div>
<div class="D1"><code class="Li">WITH_FOO=true</code></div>
<div class="D1"><code class="Li">WITHOUT_BAR=true</code></div>
<div class="Pp"></div>
As a starter, you may want to copy an existing /var/db/ports/ to
  /usr/local/etc/poudriere.d/options.
<h2 class="Ss" id="Blacklist_ports">Blacklist ports</h2>
You can also specify a blacklist which will disallow the lists port origins from
  building on the matched jail. Any of the following are allowed and will all be
  used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;tree&gt;-blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-blacklist</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-blacklist</code></div>
<div class="Pp"></div>
If QEMU is being used then a special qemu blacklist is also loaded.
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/qemu-blacklist</code></div>
<h2 class="Ss" id="Create_optional_poudriere.conf">Create optional
  poudriere.conf</h2>
You can also specify an optional poudriere.conf that is pulled in depending on
  the build. Any of the following are allowed and will all be used in the order
  shown:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;tree&gt;-poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-poudriere.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</code></div>
<h2 class="Ss" id="Create_optional_make.conf">Create optional make.conf</h2>
You can also specify a global make.conf which will be used for all the jails.
  Any of the following are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;tree&gt;-make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-make.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-make.conf</code></div>
<h2 class="Ss" id="Create_optional_src.conf">Create optional src.conf</h2>
You can also specify a global src.conf which will be used for building jails
  with the <b class="Cm">jail -c</b> subcommand. Any of the following are
  allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/src.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-src.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src.conf</code></div>
<h2 class="Ss" id="Create_optional_src-env.conf">Create optional
  src-env.conf</h2>
You can also specify a global src-env.conf which will be used for building jails
  with the <b class="Cm">jail -c</b> subcommand. Any of the following are
  allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/src-env.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;setname&gt;-src-env.conf</code></div>
<div class="D1"><code class="Li">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src-env.conf</code></div>
<h1 class="Sh" id="CAVEATS">CAVEATS</h1>
<h2 class="Ss" id="Jailname">Jailname</h2>
<b class="Fl">-j</b>, <b class="Fl">-z</b> and <b class="Fl">-p</b> are all used
  in the name of the jail.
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
<a class="Lk" href="http://svn.freebsd.org/viewvc/base?view=revision&amp;revision=209820">http://svn.freebsd.org/viewvc/base?view=revision&amp;revision=209820</a>
<h1 class="Sh" id="BUGS">BUGS</h1>
In case of bugs, feel free to file a report:
<div class="Pp"></div>
<a class="Lk" href="https://github.com/freebsd/poudriere/issues">https://github.com/freebsd/poudriere/issues</a>
<h1 class="Sh" id="AUTHORS">AUTHORS</h1>
<span class="An">Baptiste Daroussin</span> &#10216;bapt@FreeBSD.org&#10217;
<br/>
<span class="An">Bryan Drewery</span> &#10216;bdrewery@FreeBSD.org&#10217;</div>
<table class="foot">
  <tr>
    <td class="foot-date">June 3, 2017</td>
    <td class="foot-os">FreeBSD 12.0-CURRENT</td>
  </tr>
</table>
