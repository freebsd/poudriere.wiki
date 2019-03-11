### This page is auto-generated from src/bin/poudriere.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere</code> &#x2014;
<div class="Nd" title="Nd">bulk package builder and port tester</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td><var class="Ar" title="Ar">poudriere-options</var>
      <code class="Cm" title="Cm">command</code>
      [<div class="Op"><var class="Ar" title="Ar">command-options</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
The <code class="Nm" title="Nm">poudriere</code> tool is used to build packages
  from the ports tree. It can also be used to test a single port.
<h1 class="Sh" title="Sh" id="GLOBAL_OPTIONS"><a class="permalink" href="#GLOBAL_OPTIONS">GLOBAL
  OPTIONS</a></h1>
<code class="Nm" title="Nm">poudriere</code> accepts the following global
  options.
<dl class="Bl-tag">
  <dt><a class="permalink" href="#e"><code class="Fl" title="Fl" id="e">-e</code></a>
    <var class="Ar" title="Ar">etcdir</var></dt>
  <dd>Path to the directory where <code class="Nm" title="Nm">poudriere</code>
      will find its configuration data. See
      <a class="Sx" title="Sx" href="#FILES">FILES</a> and
      <a class="Sx" title="Sx" href="#ENVIRONMENT">ENVIRONMENT</a> for more
      information.</dd>
  <dt><a class="permalink" href="#A"><code class="Fl" title="Fl" id="A">-A</code></a></dt>
  <dd>Force color support, even if not in a TTY.</dd>
  <dt><a class="permalink" href="#N"><code class="Fl" title="Fl" id="N">-N</code></a></dt>
  <dd>Disable color support.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" title="Fl" id="v">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
</dl>
<h1 class="Sh" title="Sh" id="COMMANDS"><a class="permalink" href="#COMMANDS">COMMANDS</a></h1>
The first argument to <code class="Nm" title="Nm">poudriere</code> must be a
  <code class="Cm" title="Cm">command</code> from the following list:
<dl class="Bl-tag">
  <dt><a class="permalink" href="#bulk"><code class="Cm" title="Cm" id="bulk">bulk</code></a>
    (<a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>)</dt>
  <dd>This command makes a ready-to-export package tree, and fills it with
      binary packages built from a given list of ports. During the build, hit ^T
      to send <code class="Dv" title="Dv">SIGINFO</code> and show stats and
      progress about the build.</dd>
  <dt><a class="permalink" href="#image"><code class="Cm" title="Cm" id="image">image</code></a>
    (<a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>)</dt>
  <dd>This command creates images.</dd>
  <dt><a class="permalink" href="#jail"><code class="Cm" title="Cm" id="jail">jail</code></a>
    (<a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>)</dt>
  <dd>This command manages the <code class="Nm" title="Nm">poudriere</code>
      jails which are used as different building environments.</dd>
  <dt><a class="permalink" href="#ports"><code class="Cm" title="Cm" id="ports">ports</code></a>
    (<a class="Xr" title="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>)</dt>
  <dd>This command provides management of different portstrees which will be
      used by <code class="Nm" title="Nm">poudriere</code>.</dd>
  <dt><a class="permalink" href="#testport"><code class="Cm" title="Cm" id="testport">testport</code></a>
    (<a class="Xr" title="Xr" href="poudriere-testport.8-devel">poudriere-testport(8)</a>)</dt>
  <dd>This command, mainly targeted at ports developers, launches a test on a
      given port (useful before submitting/committing a port).</dd>
  <dt><a class="permalink" href="#options"><code class="Cm" title="Cm" id="options">options</code></a>
    (<a class="Xr" title="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>)</dt>
  <dd>This command configures the options for a given port</dd>
  <dt><a class="permalink" href="#logclean"><code class="Cm" title="Cm" id="logclean">logclean</code></a>
    (<a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>)</dt>
  <dd>This command will cleanup old logfiles</dd>
  <dt><a class="permalink" href="#distclean"><code class="Cm" title="Cm" id="distclean">distclean</code></a>
    (<a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>)</dt>
  <dd>This command will cleanup old distfiles</dd>
  <dt><a class="permalink" href="#pkgclean"><code class="Cm" title="Cm" id="pkgclean">pkgclean</code></a>
    (<a class="Xr" title="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>)</dt>
  <dd>This command will cleanup old and unwanted packages</dd>
  <dt><a class="permalink" href="#queue"><code class="Cm" title="Cm" id="queue">queue</code></a>
    (<a class="Xr" title="Xr" href="poudriere-queue.8-devel">poudriere-queue(8)</a>)</dt>
  <dd>This command allows a non-root user to queue
      <code class="Nm" title="Nm">poudriere</code> commands. It is currently
      <b class="Sy" title="Sy">EXPERIMENTAL</b>. Using it requires starting
      <b class="Sy" title="Sy">poudriered</b> via the provided rc script.</dd>
  <dt><a class="permalink" href="#status"><code class="Cm" title="Cm" id="status">status</code></a>
    (<a class="Xr" title="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>)</dt>
  <dd>This command shows status of current and previous builds</dd>
  <dt><a class="permalink" href="#version"><code class="Cm" title="Cm" id="version">version</code></a>
    (<a class="Xr" title="Xr" href="poudriere-version.8-devel">poudriere-version(8)</a>)</dt>
  <dd>Show version of <code class="Nm" title="Nm">poudriere</code>.</dd>
</dl>
<h1 class="Sh" title="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm" title="Nm">poudriere</code> command may use the following
  environment variables:
<dl class="Bl-tag">
  <dt><b class="Sy" title="Sy">POUDRIERE_ETC</b></dt>
  <dd>If specified, the path to poudriere's config directory. Defaults to
      <span class="Pa" title="Pa">/usr/local/etc</span>.</dd>
  <dt><b class="Sy" title="Sy">UMASK</b></dt>
  <dd>The umask for files created by
      <code class="Nm" title="Nm">poudriere</code>. Defaults to
      <b class="Sy" title="Sy">022.</b></dd>
</dl>
<div class="Pp"></div>
The <code class="Nm" title="Nm">jail</code> and
  <code class="Nm" title="Nm">ports</code> subcommands may additionally use the
  following environment variables:
<dl class="Bl-tag">
  <dt><b class="Sy" title="Sy">FETCH_BIND_ADDRESS</b></dt>
  <dd>The bind address used by
      <a class="Xr" title="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" title="Xr" href="fetch.3-devel">fetch(3)</a> for more
      details.</dd>
  <dt><b class="Sy" title="Sy">HTTP_PROXY HTTP_* http_* FTP_PROXY FTP_* http_*
    SSL_* NO_PROXY no_proxy</b></dt>
  <dd>The proxy configuration for
      <a class="Xr" title="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" title="Xr" href="fetch.3-devel">fetch(3)</a> for other
      supported proxy environment variables.</dd>
</dl>
<div class="Pp"></div>
The <code class="Nm" title="Nm">jail</code> subcommand may additionally use the
  following environment variable:
<dl class="Bl-tag">
  <dt><b class="Sy" title="Sy">MAKEOBJDIRPREFIX</b></dt>
  <dd style="width: auto;">&#x00A0;</dd>
</dl>
<h1 class="Sh" title="Sh" id="FILES"><a class="permalink" href="#FILES">FILES</a></h1>
<dl class="Bl-tag Bl-compact">
  <dt><span class="Pa" title="Pa">POUDRIERE_ETC/poudriere.conf</span></dt>
  <dd>See self-documented
      <span class="Pa" title="Pa">/usr/local/etc/poudriere.conf.sample</span>
      for example.</dd>
  <dt><span class="Pa" title="Pa">POUDRIERE_ETC/poudriere.d/poudriere.conf</span></dt>
  <dd>The configuration can be stored in the poudriere.d directory as well.</dd>
  <dt><span class="Pa" title="Pa">POUDRIERE_ETC/poudriere.d</span></dt>
  <dd>This directory contains various configuration files for the different
      jails.</dd>
</dl>
<h1 class="Sh" title="Sh" id="EXIT_STATUS"><a class="permalink" href="#EXIT_STATUS">EXIT
  STATUS</a></h1>
The <code class="Nm" title="Nm">poudriere</code> utility exits&#x00A0;0 on
  success, and&#x00A0;&gt;0 if an error occurs.
<h1 class="Sh" title="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<h2 class="Ss" title="Ss" id="Bulk_build_of_specific_binary_packages"><a class="permalink" href="#Bulk_build_of_specific_binary_packages">Bulk
  build of specific binary packages</a></h2>
This first example provides a guide on how to use
  <code class="Nm" title="Nm">poudriere</code> for bulk build packages.
<div class="Pp"></div>
[Prepare infrastructure]
<div class="Pp"></div>
First you have to create a jail, which will hold all the building infrastructure
  needs.
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">poudriere jail -c -v 8.2-RELEASE -a
  amd64 -j 82amd64</code></div>
<div class="Pp"></div>
A jail will take approximately 3GB of space.
<div class="Pp"></div>
Of course you can use another version of <span class="Ux">FreeBSD</span>,
  regardless of what version you are running. amd64 users can choose i386 arch
  like in this example:
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">poudriere jail -c -v 8.1-RELEASE -a
  i386 -j 81i386</code></div>
<div class="Pp"></div>
This command will fetch and install a minimal jail, small (~400MB) so you can
  create a lot of them. It will install the jail under the pool you have chosen,
  at poudriere/jailname.
<div class="Pp"></div>
You also need to have at least one ports tree to build packages from, so let us
  take the default configuration and create a ports tree.
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">poudriere ports -c</code></div>
<div class="Pp"></div>
A ports tree will take approximately 4GB of space.
<div class="Pp"></div>
[Specify a list of ports you want to build]
<div class="Pp"></div>
Create a flat text file in which you put the ports you want to see built by
  <code class="Nm" title="Nm">poudriere</code>:
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">echo 'sysutils/screen' &gt;
  ~/pkglist</code></div>
<div class="Bd Bd-indent"><code class="Li">echo 'editors/vim' &gt;&gt;
  ~/pkglist</code></div>
<div class="Pp"></div>
Any line starting with the hash sign will be treated as a comment.
<div class="Pp"></div>
[Launch the bulk build]
<div class="Pp"></div>
Now you can launch the bulk build. At minimum the jail and list of packages to
  build must be specified.
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">poudriere bulk -f ~/pkglist -j
  81i386</code></div>
<div class="Pp"></div>
[Find your packages]
<div class="Pp"></div>
Once the bulk build is over, you can meet your shiny new packages here:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/poudriere/data/packages/81i386</span></code></div>
<div class="Pp"></div>
with 81i386 as the name of the jail.
<h2 class="Ss" title="Ss" id="Test_a_single_port"><a class="permalink" href="#Test_a_single_port">Test
  a single port</a></h2>
This second example show how to use <code class="Nm" title="Nm">poudriere</code>
  for a single port. Take the example of building a single port;
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">poudriere testport -o category/port
  -j myjail</code></div>
<div class="Pp"></div>
all the tests will be done in myjail.
<div class="Pp"></div>
It starts the jail, then mount the ports tree (nullfs), then mounts the package
  dir (poudriere/data/packages/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;),
  then it mounts the ~/ports-cvs/mybeautifulporttotest (nullfs) it builds all
  the dependencies (except runtime ones) and log it to
  poudriere/data/logs/testport/jailname/default/mybeautifulporttotest.log).
<div class="Pp"></div>
If packages for the dependencies already exist, then
  <code class="Nm" title="Nm">poudriere</code> will use them.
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
Poudriere will try to: install it, create a package from it, deinstall it, check
  for cruft left behind and propose the line to add to pkg-plist if needed.
<div class="Pp"></div>
Poudriere is very easy to extend so that additional tests can be easily added.
<h1 class="Sh" title="Sh" id="FLAVORS"><a class="permalink" href="#FLAVORS">FLAVORS</a></h1>
<code class="Cm" title="Cm">bulk -a</code> will build all FLAVORS for each port.
  Otherwise <code class="Cm" title="Cm">bulk</code> and
  <code class="Cm" title="Cm">testport</code> use the following rules:
<ul class="Bl-bullet Bl-compact">
  <li>A FLAVOR of <b class="Sy" title="Sy">bar</b> for port
      <span class="Pa" title="Pa">devel/foo</span> is specified as
      <b class="Sy" title="Sy">devel/foo@bar</b>.</li>
</ul>
<div class="Pp"></div>
If <var class="Va" title="Va">FLAVOR_DEFAULT_ALL</var> is not set, or is set to
  <b class="Sy" title="Sy">no</b> (the default), in
  <span class="Pa" title="Pa">poudriere.conf,</span> then:
<ul class="Bl-bullet Bl-compact">
  <li>All FLAVORS for a port, without a specified FLAVOR, will be built using
      the FLAVOR <b class="Sy" title="Sy">all</b>:
      <b class="Sy" title="Sy">devel/foo@all</b>.</li>
  <li>The first (default) FLAVOR for a port is built by not specifying a FLAVOR:
      <b class="Sy" title="Sy">devel/foo</b>.</li>
</ul>
<div class="Pp"></div>
If <var class="Va" title="Va">FLAVOR_DEFAULT_ALL</var> is set to
  <b class="Sy" title="Sy">yes</b> in
  <span class="Pa" title="Pa">poudriere.conf,</span> then:
<ul class="Bl-bullet Bl-compact">
  <li>All FLAVORS for a port, without a specified FLAVOR, will be built:
      <b class="Sy" title="Sy">devel/foo</b>.</li>
  <li>The first (default) FLAVOR for a port is built by specifying the FLAVOR
      <b class="Sy" title="Sy">-</b>:
    <b class="Sy" title="Sy">devel/foo@-</b></li>
</ul>
<h2 class="Ss" title="Ss" id="Known_issues"><a class="permalink" href="#Known_issues">Known
  issues</a></h2>
<ul class="Bl-bullet">
  <li>An invalid FLAVOR for a port will cause an error during dependency
      calculation.</li>
  <li>MOVED entries do not support a source FLAVOR, only a target one.</li>
</ul>
<h1 class="Sh" title="Sh" id="CUSTOMISATION"><a class="permalink" href="#CUSTOMISATION">CUSTOMISATION</a></h1>
For bulk building, you can customize binary packages produced by
  <code class="Nm" title="Nm">poudriere</code> by changing build options port by
  port, and you can also specify building directives in a make.conf file.
<h2 class="Ss" title="Ss" id="Custom_build_options"><a class="permalink" href="#Custom_build_options">Custom
  build options</a></h2>
Before building a package, <code class="Nm" title="Nm">poudriere</code> can
  mount a directory containing option files if available.
  <code class="Nm" title="Nm">poudriere</code> will check for any of these
  directories in this order:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/options</span></code></div>
<div class="Pp"></div>
If a directory with this name exists, it is null-mounted into the
  <span class="Pa" title="Pa">/var/db/ports/</span> directory of the jail, thus
  allowing to build package with custom OPTIONS.
<div class="Pp"></div>
The <code class="Cm" title="Cm">options</code> subcommand can be used to easily
  configure options in the correct directory.
<div class="Pp"></div>
This directory has the usual layout for options: it contains one directory per
  port (the name of the port) containing an 'options' file with lines similar
  to:
<div class="Pp"></div>
<div class="Bd Bd-indent"><code class="Li">WITH_FOO=true</code></div>
<div class="Bd Bd-indent"><code class="Li">WITHOUT_BAR=true</code></div>
<div class="Pp"></div>
As a starter, you may want to copy an existing
  <span class="Pa" title="Pa">/var/db/ports/</span> to
  <span class="Pa" title="Pa">/usr/local/etc/poudriere.d/options</span>.
<h2 class="Ss" title="Ss" id="Blacklist_ports"><a class="permalink" href="#Blacklist_ports">Blacklist
  ports</a></h2>
You can also specify a blacklist which will disallow the lists port origins from
  building on the matched jail. Any of the following are allowed and will all be
  used in the order shown:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-blacklist</span></code></div>
<div class="Pp"></div>
If QEMU is being used then a special qemu blacklist is also loaded.
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/qemu-blacklist</span></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_poudriere.conf"><a class="permalink" href="#Create_optional_poudriere.conf">Create
  optional poudriere.conf</a></h2>
You can also specify an optional poudriere.conf that is pulled in depending on
  the build. Any of the following are allowed and will all be used in the order
  shown:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_make.conf"><a class="permalink" href="#Create_optional_make.conf">Create
  optional make.conf</a></h2>
You can also specify a global make.conf which will be used for all the jails.
  Any of the following are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/make.conf</span></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_src.conf"><a class="permalink" href="#Create_optional_src.conf">Create
  optional src.conf</a></h2>
You can also specify a global src.conf which will be used for building jails
  with the <code class="Cm" title="Cm">jail -c</code> subcommand. Any of the
  following are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src.conf</span></code></div>
<h2 class="Ss" title="Ss" id="Create_optional_src_env.conf"><a class="permalink" href="#Create_optional_src_env.conf">Create
  optional src-env.conf</a></h2>
You can also specify a global src-env.conf which will be used for building jails
  with the <code class="Cm" title="Cm">jail -c</code> subcommand. Any of the
  following are allowed and will all be used in the order shown:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/src-env.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src-env.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src-env.conf</span></code></div>
<h2 class="Ss" title="Ss" id="Hooks"><a class="permalink" href="#Hooks">Hooks</a></h2>
Hook scripts may be loaded in any of the following paths:
<div class="Pp"></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/&lt;hook&gt;.sh</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa" title="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/&lt;hook&gt;.sh</span></code></div>
<div class="Pp"></div>
For specific hook documentation see:
  <a class="Lk" title="Lk" href="https://github.com/freebsd/poudriere/wiki/hooks">https://github.com/freebsd/poudriere/wiki/hooks</a>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="jail.8-devel">jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-queue.8-devel">poudriere-queue(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-testport.8-devel">poudriere-testport(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-version.8-devel">poudriere-version(8)</a>
<h1 class="Sh" title="Sh" id="BUGS"><a class="permalink" href="#BUGS">BUGS</a></h1>
In case of bugs, feel free to file a report:
<div class="Pp"></div>
<a class="Lk" title="Lk" href="https://github.com/freebsd/poudriere/issues">https://github.com/freebsd/poudriere/issues</a>
<h1 class="Sh" title="Sh" id="AUTHORS"><a class="permalink" href="#AUTHORS">AUTHORS</a></h1>
<span class="An" title="An">Baptiste Daroussin</span>
  &#x27E8;bapt@FreeBSD.org&#x27E9;
<br/>
<span class="An" title="An">Bryan Drewery</span>
  &#x27E8;bdrewery@FreeBSD.org&#x27E9;</div>
<table class="foot">
  <tr>
    <td class="foot-date">March 4, 2019</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
