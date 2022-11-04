### This page is auto-generated from src/bin/poudriere.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere</code> &#x2014; <span class="Nd">bulk
    package builder and port tester</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><var class="Ar">poudriere-options</var> <code class="Cm">command</code>
      [<var class="Ar">command-options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">The <code class="Nm">poudriere</code> tool is used to build
    packages from the ports tree. It can also be used to test a single port.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="GLOBAL_OPTIONS"><a class="permalink" href="#GLOBAL_OPTIONS">GLOBAL
  OPTIONS</a></h1>
<p class="Pp"><code class="Nm">poudriere</code> accepts the following global
    options.</p>
<dl class="Bl-tag">
  <dt id="e"><a class="permalink" href="#e"><code class="Fl">-e</code></a>
    <var class="Ar">etcdir</var></dt>
  <dd>Path to the directory where <code class="Nm">poudriere</code> will find
      its configuration data. See <a class="Sx" href="#FILES">FILES</a> and
      <a class="Sx" href="#ENVIRONMENT">ENVIRONMENT</a> for more
    information.</dd>
  <dt id="A"><a class="permalink" href="#A"><code class="Fl">-A</code></a></dt>
  <dd>Force color support, even if not in a TTY.</dd>
  <dt id="N"><a class="permalink" href="#N"><code class="Fl">-N</code></a></dt>
  <dd>Disable color support.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="COMMANDS"><a class="permalink" href="#COMMANDS">COMMANDS</a></h1>
<p class="Pp">The first argument to <code class="Nm">poudriere</code> must be a
    <code class="Cm">command</code> from the following list:</p>
<dl class="Bl-tag">
  <dt id="bulk"><a class="permalink" href="#bulk"><code class="Cm">bulk</code></a>
    (<a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>)</dt>
  <dd>This command makes a ready-to-export package tree, and fills it with
      binary packages built from a given list of ports. During the build, hit ^T
      to send <code class="Dv">SIGINFO</code> and show stats and progress about
      the build.</dd>
  <dt id="image"><a class="permalink" href="#image"><code class="Cm">image</code></a>
    (<a class="Xr" href="poudriere-image.8">poudriere-image(8)</a>)</dt>
  <dd>This command creates images.</dd>
  <dt id="jail"><a class="permalink" href="#jail"><code class="Cm">jail</code></a>
    (<a class="Xr" href="poudriere-jail.8">poudriere-jail(8)</a>)</dt>
  <dd>This command manages the <code class="Nm">poudriere</code> jails which are
      used as different building environments.</dd>
  <dt id="ports"><a class="permalink" href="#ports"><code class="Cm">ports</code></a>
    (<a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>)</dt>
  <dd>This command provides management of different portstrees which will be
      used by <code class="Nm">poudriere</code>.</dd>
  <dt id="testport"><a class="permalink" href="#testport"><code class="Cm">testport</code></a>
    (<a class="Xr" href="poudriere-testport.8">poudriere-testport(8)</a>)</dt>
  <dd>This command, mainly targeted at ports developers, launches a test on a
      given port (useful before submitting/committing a port).</dd>
  <dt id="options"><a class="permalink" href="#options"><code class="Cm">options</code></a>
    (<a class="Xr" href="poudriere-options.8">poudriere-options(8)</a>)</dt>
  <dd>This command configures the options for a given port</dd>
  <dt id="logclean"><a class="permalink" href="#logclean"><code class="Cm">logclean</code></a>
    (<a class="Xr" href="poudriere-logclean.8">poudriere-logclean(8)</a>)</dt>
  <dd>This command will cleanup old logfiles</dd>
  <dt id="distclean"><a class="permalink" href="#distclean"><code class="Cm">distclean</code></a>
    (<a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>)</dt>
  <dd>This command will cleanup old distfiles</dd>
  <dt id="pkgclean"><a class="permalink" href="#pkgclean"><code class="Cm">pkgclean</code></a>
    (<a class="Xr" href="poudriere-pkgclean.8">poudriere-pkgclean(8)</a>)</dt>
  <dd>This command will cleanup old and unwanted packages</dd>
  <dt id="queue"><a class="permalink" href="#queue"><code class="Cm">queue</code></a>
    (<a class="Xr" href="poudriere-queue.8">poudriere-queue(8)</a>)</dt>
  <dd>This command allows a non-root user to queue
      <code class="Nm">poudriere</code> commands. It is currently
      <a class="permalink" href="#EXPERIMENTAL"><b class="Sy" id="EXPERIMENTAL">EXPERIMENTAL</b></a>.
      Using it requires starting
      <a class="permalink" href="#poudriered"><b class="Sy" id="poudriered">poudriered</b></a>
      via the provided rc script.</dd>
  <dt id="status"><a class="permalink" href="#status"><code class="Cm">status</code></a>
    (<a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>)</dt>
  <dd>This command shows status of current and previous builds</dd>
  <dt id="version"><a class="permalink" href="#version"><code class="Cm">version</code></a>
    (<a class="Xr" href="poudriere-version.8">poudriere-version(8)</a>)</dt>
  <dd>Show version of <code class="Nm">poudriere</code>.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<p class="Pp">The <code class="Nm">poudriere</code> command may use the
    following environment variables:</p>
<dl class="Bl-tag">
  <dt id="POUDRIERE_ETC"><a class="permalink" href="#POUDRIERE_ETC"><b class="Sy">POUDRIERE_ETC</b></a></dt>
  <dd>If specified, the path to poudriere's config directory. Defaults to
      <span class="Pa">/usr/local/etc</span>.</dd>
  <dt id="UMASK"><a class="permalink" href="#UMASK"><b class="Sy">UMASK</b></a></dt>
  <dd>The umask for files created by <code class="Nm">poudriere</code>. Defaults
      to
    <a class="permalink" href="#022."><b class="Sy" id="022.">022.</b></a></dd>
</dl>
<p class="Pp">The <code class="Nm">jail</code> and <code class="Nm">ports</code>
    subcommands may additionally use the following environment variables:</p>
<dl class="Bl-tag">
  <dt id="FETCH_BIND_ADDRESS"><a class="permalink" href="#FETCH_BIND_ADDRESS"><b class="Sy">FETCH_BIND_ADDRESS</b></a></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for more details.</dd>
  <dt id="HTTP_PROXY"><a class="permalink" href="#HTTP_PROXY"><b class="Sy">HTTP_PROXY
    HTTP_* http_* FTP_PROXY FTP_* http_* SSL_* NO_PROXY no_proxy</b></a></dt>
  <dd>The proxy configuration for <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for other supported proxy
      environment variables.</dd>
</dl>
<p class="Pp">The <code class="Nm">jail</code> subcommand may additionally use
    the following environment variable:</p>
<dl class="Bl-tag">
  <dt id="MAKEOBJDIRPREFIX"><a class="permalink" href="#MAKEOBJDIRPREFIX"><b class="Sy">MAKEOBJDIRPREFIX</b></a></dt>
  <dd style="width: auto;">&#x00A0;</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="FILES"><a class="permalink" href="#FILES">FILES</a></h1>
<dl class="Bl-tag Bl-compact">
  <dt><span class="Pa">POUDRIERE_ETC/poudriere.conf</span></dt>
  <dd>See self-documented
      <span class="Pa">/usr/local/etc/poudriere.conf.sample</span> for
    example.</dd>
  <dt><span class="Pa">POUDRIERE_ETC/poudriere.d/poudriere.conf</span></dt>
  <dd>The configuration can be stored in the poudriere.d directory as well.</dd>
  <dt><span class="Pa">POUDRIERE_ETC/poudriere.d</span></dt>
  <dd>This directory contains various configuration files for the different
      jails.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXIT_STATUS"><a class="permalink" href="#EXIT_STATUS">EXIT
  STATUS</a></h1>
<p class="Pp">The <code class="Nm">poudriere</code> utility exits&#x00A0;0 on
    success, and&#x00A0;&gt;0 if an error occurs.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<section class="Ss">
<h2 class="Ss" id="Bulk_build_of_specific_binary_packages"><a class="permalink" href="#Bulk_build_of_specific_binary_packages">Bulk
  build of specific binary packages</a></h2>
<p class="Pp">This first example provides a guide on how to use
    <code class="Nm">poudriere</code> for bulk build packages.</p>
<p class="Pp">[Prepare infrastructure]</p>
<p class="Pp">First you have to create a jail, which will hold all the building
    infrastructure needs.</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">poudriere jail -c -v 8.2-RELEASE -a
  amd64 -j 82amd64</code></div>
<p class="Pp">A jail will take approximately 3GB of space.</p>
<p class="Pp">Of course you can use another version of
    <span class="Ux">FreeBSD</span>, regardless of what version you are running.
    amd64 users can choose i386 arch like in this example:</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">poudriere jail -c -v 8.1-RELEASE -a
  i386 -j 81i386</code></div>
<p class="Pp">This command will fetch and install a minimal jail, small (~400MB)
    so you can create a lot of them. It will install the jail under the pool you
    have chosen, at poudriere/jailname.</p>
<p class="Pp">You also need to have at least one ports tree to build packages
    from, so let us take the default configuration and create a ports tree.</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">poudriere ports -c</code></div>
<p class="Pp">A ports tree will take approximately 4GB of space.</p>
<p class="Pp">[Specify a list of ports you want to build]</p>
<p class="Pp">Create a flat text file in which you put the ports you want to see
    built by <code class="Nm">poudriere</code>:</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">echo 'sysutils/screen' &gt;
  ~/pkglist</code></div>
<div class="Bd Bd-indent"><code class="Li">echo 'editors/vim' &gt;&gt;
  ~/pkglist</code></div>
<p class="Pp">Any line starting with the hash sign will be treated as a
  comment.</p>
<p class="Pp">[Launch the bulk build]</p>
<p class="Pp">Now you can launch the bulk build. At minimum the jail and list of
    packages to build must be specified.</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">poudriere bulk -f ~/pkglist -j
  81i386</code></div>
<p class="Pp">[Find your packages]</p>
<p class="Pp">Once the bulk build is over, you can meet your shiny new packages
    here:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/poudriere/data/packages/81i386</span></code></div>
<p class="Pp">with 81i386 as the name of the jail.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="Test_a_single_port"><a class="permalink" href="#Test_a_single_port">Test
  a single port</a></h2>
<p class="Pp">This second example show how to use
    <code class="Nm">poudriere</code> for a single port. Take the example of
    building a single port;</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">poudriere testport -o category/port
  -j myjail</code></div>
<p class="Pp">all the tests will be done in myjail.</p>
<p class="Pp">It starts the jail, then mount the ports tree (nullfs), then
    mounts the package dir
    (poudriere/data/packages/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;),
    then it mounts the ~/ports-cvs/mybeautifulporttotest (nullfs) it builds all
    the dependencies (except runtime ones) and log it to
    poudriere/data/logs/testport/jailname/default/mybeautifulporttotest.log).</p>
<p class="Pp">If packages for the dependencies already exist, then
    <code class="Nm">poudriere</code> will use them.</p>
<p class="Pp">When all the dependencies are built, packages for them are created
    so that next time it will be faster.</p>
<p class="Pp">All the dependency phase is done with PREFIX == LOCALBASE.</p>
<p class="Pp">After that it will build the port itself with LOCALBASE != PREFIX
    and log the build to
    poudriere/data/logs/testport/jailname/default/mybeautifulporttotest.log</p>
<p class="Pp">Poudriere will try to: install it, create a package from it,
    deinstall it, check for cruft left behind and propose the line to add to
    pkg-plist if needed.</p>
<p class="Pp">Poudriere is very easy to extend so that additional tests can be
    easily added.</p>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="FLAVORS"><a class="permalink" href="#FLAVORS">FLAVORS</a></h1>
<p class="Pp"><code class="Cm">bulk -a</code> will build all FLAVORS for each
    port. Otherwise <code class="Cm">bulk</code> and
    <code class="Cm">testport</code> use the following rules:</p>
<ul class="Bl-bullet Bl-compact">
  <li id="bar">A FLAVOR of
      <a class="permalink" href="#bar"><b class="Sy">bar</b></a> for port
      <span class="Pa">devel/foo</span> is specified as
      <a class="permalink" href="#devel/foo@bar"><b class="Sy" id="devel/foo@bar">devel/foo@bar</b></a>.</li>
</ul>
<p class="Pp" id="no">If <var class="Va">FLAVOR_DEFAULT_ALL</var> is not set, or
    is set to <a class="permalink" href="#no"><b class="Sy">no</b></a> (the
    default), in <span class="Pa">poudriere.conf,</span> then:</p>
<ul class="Bl-bullet Bl-compact">
  <li id="all">All FLAVORS for a port, without a specified FLAVOR, will be built
      using the FLAVOR
      <a class="permalink" href="#all"><b class="Sy">all</b></a>:
      <a class="permalink" href="#devel/foo@all"><b class="Sy" id="devel/foo@all">devel/foo@all</b></a>.</li>
  <li>The first (default) FLAVOR for a port is built by not specifying a FLAVOR:
      <b class="Sy">devel/foo</b>.</li>
</ul>
<p class="Pp" id="yes">If <var class="Va">FLAVOR_DEFAULT_ALL</var> is set to
    <a class="permalink" href="#yes"><b class="Sy">yes</b></a> in
    <span class="Pa">poudriere.conf,</span> then:</p>
<ul class="Bl-bullet Bl-compact">
  <li>All FLAVORS for a port, without a specified FLAVOR, will be built:
      <b class="Sy">devel/foo</b>.</li>
  <li id="devel/foo@-">The first (default) FLAVOR for a port is built by
      specifying the FLAVOR <b class="Sy">-</b>:
      <a class="permalink" href="#devel/foo@-"><b class="Sy">devel/foo@-</b></a></li>
</ul>
<section class="Ss">
<h2 class="Ss" id="Known_issues"><a class="permalink" href="#Known_issues">Known
  issues</a></h2>
<ul class="Bl-bullet">
  <li>An invalid FLAVOR for a port will cause an error during dependency
      calculation.</li>
  <li>MOVED entries do not support a source FLAVOR, only a target one.</li>
</ul>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="CUSTOMIZATION"><a class="permalink" href="#CUSTOMIZATION">CUSTOMIZATION</a></h1>
<p class="Pp">For bulk building, you can customize binary packages produced by
    <code class="Nm">poudriere</code> by changing build options port by port,
    and you can also specify building directives in a make.conf file.</p>
<section class="Ss">
<h2 class="Ss" id="Custom_build_options"><a class="permalink" href="#Custom_build_options">Custom
  build options</a></h2>
<p class="Pp">Before building a package, <code class="Nm">poudriere</code> can
    mount a directory containing option files if available.
    <code class="Nm">poudriere</code> will check for any of these directories in
    this order:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-options</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/options</span></code></div>
<p class="Pp">If a directory with this name exists, it is null-mounted into the
    <span class="Pa">/var/db/ports/</span> directory of the jail, thus allowing
    to build package with custom OPTIONS.</p>
<p class="Pp">The <code class="Cm">options</code> subcommand can be used to
    easily configure options in the correct directory.</p>
<p class="Pp">This directory has the usual layout for options: it contains one
    directory per port (the name of the port) containing an 'options' file with
    lines similar to:</p>
<p class="Pp"></p>
<div class="Bd Bd-indent"><code class="Li">WITH_FOO=true</code></div>
<div class="Bd Bd-indent"><code class="Li">WITHOUT_BAR=true</code></div>
<p class="Pp">As a starter, you may want to copy an existing
    <span class="Pa">/var/db/ports/</span> to
    <span class="Pa">/usr/local/etc/poudriere.d/options</span>.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="Blacklist_ports"><a class="permalink" href="#Blacklist_ports">Blacklist
  ports</a></h2>
<p class="Pp">You can also specify a blacklist which will disallow the lists
    port origins from building on the matched jail. Any of the following are
    allowed and will all be used in the order shown:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-blacklist</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-blacklist</span></code></div>
<p class="Pp">If QEMU is being used then a special qemu blacklist is also
    loaded.</p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/qemu-blacklist</span></code></div>
</section>
<section class="Ss">
<h2 class="Ss" id="Create_optional_poudriere.conf"><a class="permalink" href="#Create_optional_poudriere.conf">Create
  optional poudriere.conf</a></h2>
<p class="Pp">You can also specify an optional poudriere.conf that is pulled in
    depending on the build. Any of the following are allowed and will all be
    used in the order shown:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-poudriere.conf</span></code></div>
</section>
<section class="Ss">
<h2 class="Ss" id="Create_optional_make.conf"><a class="permalink" href="#Create_optional_make.conf">Create
  optional make.conf</a></h2>
<p class="Pp">You can also specify a global make.conf which will be used for all
    the jails. Any of the following are allowed and will all be used in the
    order shown:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;tree&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-&lt;tree&gt;-&lt;setname&gt;-make.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/make.conf</span></code></div>
</section>
<section class="Ss">
<h2 class="Ss" id="Create_optional_src.conf"><a class="permalink" href="#Create_optional_src.conf">Create
  optional src.conf</a></h2>
<p class="Pp">You can also specify a global src.conf which will be used for
    building jails with the <code class="Cm">jail -c</code> subcommand. Any of
    the following are allowed and will all be used in the order shown:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src.conf</span></code></div>
</section>
<section class="Ss">
<h2 class="Ss" id="Create_optional_src-env.conf"><a class="permalink" href="#Create_optional_src-env.conf">Create
  optional src-env.conf</a></h2>
<p class="Pp">You can also specify a global src-env.conf which will be used for
    building jails with the <code class="Cm">jail -c</code> subcommand. Any of
    the following are allowed and will all be used in the order shown:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/src-env.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;setname&gt;-src-env.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src-env.conf</span></code></div>
</section>
<section class="Ss">
<h2 class="Ss" id="Hooks"><a class="permalink" href="#Hooks">Hooks</a></h2>
<p class="Pp">Hook scripts may be loaded in any of the following paths:</p>
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/hooks/&lt;hook&gt;.sh</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/hooks/plugins/&lt;plugin&gt;/&lt;hook&gt;.sh</span></code></div>
<p class="Pp">For specific hook documentation see:
    <a class="Lk" href="https://github.com/freebsd/poudriere/wiki/hooks">https://github.com/freebsd/poudriere/wiki/hooks</a></p>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="jail.8">jail(8)</a>,
    <a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>,
    <a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-image.8">poudriere-image(8)</a>,
    <a class="Xr" href="poudriere-jail.8">poudriere-jail(8)</a>,
    <a class="Xr" href="poudriere-logclean.8">poudriere-logclean(8)</a>,
    <a class="Xr" href="poudriere-options.8">poudriere-options(8)</a>,
    <a class="Xr" href="poudriere-pkgclean.8">poudriere-pkgclean(8)</a>,
    <a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>,
    <a class="Xr" href="poudriere-queue.8">poudriere-queue(8)</a>,
    <a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>,
    <a class="Xr" href="poudriere-testport.8">poudriere-testport(8)</a>,
    <a class="Xr" href="poudriere-version.8">poudriere-version(8)</a></p>
</section>
<section class="Sh">
<h1 class="Sh" id="BUGS"><a class="permalink" href="#BUGS">BUGS</a></h1>
<p class="Pp">In case of bugs, feel free to file a report:</p>
<p class="Pp"><a class="Lk" href="https://github.com/freebsd/poudriere/issues">https://github.com/freebsd/poudriere/issues</a></p>
</section>
<section class="Sh">
<h1 class="Sh" id="AUTHORS"><a class="permalink" href="#AUTHORS">AUTHORS</a></h1>
<p class="Pp"><span class="An">Baptiste Daroussin</span>
    &#x27E8;bapt@FreeBSD.org&#x27E9;
  <br/>
  <span class="An">Bryan Drewery</span> &#x27E8;bdrewery@FreeBSD.org&#x27E9;</p>
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">March 4, 2019</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
