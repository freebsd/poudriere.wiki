### This page is auto-generated from src/bin/poudriere-bulk.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-BULK(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-BULK(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-bulk</code> &#x2014;
<div class="Nd" title="Nd">build a ready-to-export package tree</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">bulk</code>
      <var class="Ar" title="Ar">subcommand</var>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">bulk</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]
      <var class="Ar" title="Ar">origin</var>
      [<div class="Op"><var class="Ar" title="Ar">origin2 ...</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command makes a ready-to-export package tree, and fills it with binary
  packages built from a given list of ports. During the build, hit ^T to send
  <code class="Dv" title="Dv">SIGINFO</code> and show stats and progress about
  the build.
<div class="Pp"></div>
See <a class="Sx" title="Sx" href="#FLAVORS">FLAVORS</a> in
  <a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a> for
  supported FLAVORS syntax.
<div class="Pp"></div>
See <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> in
  <a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a> to know how
  to build binary packages with options that differs from defaults.
<div class="Pp"></div>
Either a subcommand or a list of port origins must be supplied.
<h1 class="Sh" title="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" title="Fl" id="a">-a</code></a></dt>
  <dd>Build all ports in the tree with all flavors.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to build. Ports
      must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed. Multiple <code class="Fl" title="Fl">-f</code>
      <var class="Ar" title="Ar">file</var> arguments may be specified at
    once.</dd>
</dl>
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#B"><code class="Fl" title="Fl" id="B">-B</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Specify which buildname to use. By default
      <var class="Ar" title="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This
      can be used to resume a previous build and use the same log and URL paths.
      Resuming a build will not retry built/failed/skipped/ignored
    packages.</dd>
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a></dt>
  <dd>Clean <i class="Em" title="Em">all</i> previously built packages and
    logs.</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" title="Fl" id="C">-C</code></a></dt>
  <dd>Clean only the packages specified on the command line or in the file given
      by <code class="Fl" title="Fl">-f</code>
      <var class="Ar" title="Ar">file</var>. Implies
      <code class="Fl" title="Fl">-c</code> for
      <code class="Fl" title="Fl">-a</code>.</dd>
  <dt><a class="permalink" href="#F"><code class="Fl" title="Fl" id="F">-F</code></a></dt>
  <dd>Only fetch from original MASTER_SITES. Skip
      <span class="Ux">FreeBSD</span> mirrors.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Run the bulk build on the jail named
      <var class="Ar" title="Ar">name</var>.</dd>
  <dt><a class="permalink" href="#J"><code class="Fl" title="Fl" id="J">-J</code></a>
    <var class="Ar" title="Ar">number[:number]</var></dt>
  <dd>This argument specifies how many <var class="Ar" title="Ar">number</var>
      jobs will run in parallel for a bulk build. The optional second
      <var class="Ar" title="Ar">number</var> is the number of jobs used for the
      steps before the build, they are more IO bound than CPU bound, so you may
      want to use a different number. The default pre-build value is 1.25 times
      the value of the build value.</dd>
  <dt><a class="permalink" href="#i"><code class="Fl" title="Fl" id="i">-i</code></a></dt>
  <dd>Interactive mode. Enter jail for interactive testing and automatically
      cleanup when done. A local
      <a class="Xr" title="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a>
      repository configuration will be installed to
      <span class="Pa" title="Pa">LOCALBASE/etc/pkg/repos/local.conf</span> so
      that <a class="Xr" title="Xr" href="pkg.8-devel">pkg(8)</a> can be used
      with any existing packages built for the jail. The
      <span class="Ux">FreeBSD</span> repository will be disabled by
    default.</dd>
  <dt><a class="permalink" href="#I"><code class="Fl" title="Fl" id="I">-I</code></a></dt>
  <dd>Advanced Interactive mode. Leaves jail running with ports installed after
      test. When done with the jail you will need to manually shut it down:
    <div class="Bd Bd-indent"><code class="Li">poudriere jail -k -j
      JAILNAME.</code></div>
    As with <code class="Fl" title="Fl">-i</code> this will install a
      <a class="Xr" title="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a> file for
      <a class="Xr" title="Xr" href="pkg.8-devel">pkg(8)</a> usage.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a></dt>
  <dd>Dry run. Show what would be done, but do not actually build or delete any
      packages.</dd>
  <dt><a class="permalink" href="#N"><code class="Fl" title="Fl" id="N">-N</code></a></dt>
  <dd>Do not build package repository when build is completed.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd>This flag specifies on which ports <var class="Ar" title="Ar">tree</var>
      the bulk build will be done.</dd>
  <dt><a class="permalink" href="#R"><code class="Fl" title="Fl" id="R">-R</code></a></dt>
  <dd>Clean RESTRICTED packages after building.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" title="Fl" id="S">-S</code></a></dt>
  <dd>Do not recursively rebuild packages affected by other packages requiring
      incremental rebuild. This may result in broken packages if the ones they
      depend on are updated, are not ABI-compatible, and were not properly
      <b class="Sy" title="Sy">PORTREVISION</b> bumped.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" title="Fl" id="t">-t</code></a></dt>
  <dd>Add some testing to the specified ports. Add
      <code class="Fl" title="Fl">-r</code> to recursively test all port
      dependencies as well. Currently uninstalls the port, and disable parallel
      jobs for make. When used with <code class="Fl" title="Fl">-a</code> then
      <code class="Fl" title="Fl">-rk</code> are implied.</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" title="Fl" id="r">-r</code></a></dt>
  <dd>Recursively test all dependencies as well. This flag is automatically set
      when using <code class="Fl" title="Fl">-at</code>.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" title="Fl" id="k">-k</code></a></dt>
  <dd>When using <code class="Fl" title="Fl">-t</code> do not consider failures
      as fatal. Do not skip dependent ports on findings. This flag is
      automatically set when using <code class="Fl" title="Fl">-at</code>.</dd>
  <dt><a class="permalink" href="#T"><code class="Fl" title="Fl" id="T">-T</code></a></dt>
  <dd>Try building BROKEN ports by defining TRYBROKEN for the build.</dd>
  <dt><a class="permalink" href="#w"><code class="Fl" title="Fl" id="w">-w</code></a></dt>
  <dd>Save WRKDIR on build failure. The WRKDIR will be tarred up into
      <b class="Sy" title="Sy">${POUDRIERE_DATA}/wrkdirs</b>.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" title="Fl" id="v">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" title="Fl" id="z">-z</code></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build. See
      <a class="Sx" title="Sx" href="#CUSTOMISATION">CUSTOMISATION</a> in
      <a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a> for
      examples of how this is used.</dd>
</dl>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a>,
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
<h1 class="Sh" title="Sh" id="AUTHORS"><a class="permalink" href="#AUTHORS">AUTHORS</a></h1>
<span class="An" title="An">Baptiste Daroussin</span>
  &#x27E8;bapt@FreeBSD.org&#x27E9;
<br/>
<span class="An" title="An">Bryan Drewery</span>
  &#x27E8;bdrewery@FreeBSD.org&#x27E9;</div>
<table class="foot">
  <tr>
    <td class="foot-date">March 14, 2018</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
