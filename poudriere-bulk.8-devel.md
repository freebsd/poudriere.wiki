### This page is auto-generated from src/man/poudriere-bulk.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-BULK(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-BULK(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere bulk</code> &#x2014;
    <span class="Nd">build a ready-to-export package tree</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere bulk</code></td>
    <td><code class="Fl">-a</code> <code class="Fl">-j</code>
      <var class="Ar">name</var> [<code class="Fl">-CcFIikNnRrSTtvw</code>]
      [<code class="Fl">-B</code> <var class="Ar">name</var>]
      [<code class="Fl">-b</code> <var class="Ar">branch</var>]
      [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [<code class="Fl">-O</code> <var class="Ar">overlay2</var>
      <var class="Ar">...</var>]] [<code class="Fl">-p</code>
      <var class="Ar">tree</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere bulk</code></td>
    <td><code class="Fl">-f</code> <var class="Ar">file</var>
      [<code class="Fl">-f</code> <var class="Ar">file2</var>
      <var class="Ar">...</var>] <code class="Fl">-j</code>
      <var class="Ar">name</var> [<code class="Fl">-CcFIikNnRrSTtvw</code>]
      [<code class="Fl">-B</code> <var class="Ar">name</var>]
      [<code class="Fl">-b</code> <var class="Ar">branch</var>]
      [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [<code class="Fl">-O</code> <var class="Ar">overlay2</var>
      <var class="Ar">...</var>]] [<code class="Fl">-p</code>
      <var class="Ar">tree</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere bulk</code></td>
    <td><code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-CcFIikNnRrSTtvw</code>] [<code class="Fl">-B</code>
      <var class="Ar">name</var>] [<code class="Fl">-b</code>
      <var class="Ar">branch</var>] [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [<code class="Fl">-O</code> <var class="Ar">overlay2</var>
      <var class="Ar">...</var>]] [<code class="Fl">-p</code>
      <var class="Ar">tree</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>] <var class="Ar">origin ...</var></td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command makes a ready-to-export package tree, and fills it
    with binary packages built from a given list of ports. During the build, hit
    <code class="Ic">^T</code> to send <code class="Dv">SIGINFO</code> and show
    stats and progress about the build.</p>
<p class="Pp" id="FLAVORS">See the
    <a class="permalink" href="#FLAVORS"><i class="Em">FLAVORS</i></a> section
    in <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> for supported
    flavors syntax.</p>
<p class="Pp">See the <i class="Em">CUSTOMIZATION</i> section in
    <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> to learn how to
    build binary packages with options that differ from defaults.</p>
<p class="Pp" id="ALLOW_MAKE_JOBS_PACKAGES"><code class="Nm">poudriere</code>
    will disable make jobs for packages not listed in
    <a class="permalink" href="#ALLOW_MAKE_JOBS_PACKAGES"><b class="Sy">ALLOW_MAKE_JOBS_PACKAGES</b></a>,
    unless
    <a class="permalink" href="#ALLOW_MAKE_JOBS"><b class="Sy" id="ALLOW_MAKE_JOBS">ALLOW_MAKE_JOBS</b></a>
    is set in <span class="Pa">poudriere.conf</span>. The number of jobs can be
    controlled in <span class="Pa">make.conf</span> with the
    <a class="Xr" href="ports.7-devel">ports(7)</a> flags
    <a class="permalink" href="#MAKE_JOBS_NUMBER"><b class="Sy" id="MAKE_JOBS_NUMBER">MAKE_JOBS_NUMBER</b></a>
    and
    <a class="permalink" href="#MAKE_JOBS_NUMBER_LIMIT"><b class="Sy" id="MAKE_JOBS_NUMBER_LIMIT">MAKE_JOBS_NUMBER_LIMIT</b></a>.
    Beware that there is no global job control so each builder created from
    <code class="Fl">-J</code> (or the default
    <a class="permalink" href="#PARALLEL_JOBS"><b class="Sy" id="PARALLEL_JOBS">PARALLEL_JOBS</b></a>)
    will spawn as many jobs as the ports framework allows.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a></dt>
  <dd>Build all ports in the tree with all flavors.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
    <var class="Ar">file</var></dt>
  <dd>Build ports listed in the <var class="Ar">file</var>.
    <p class="Pp">The path to the <var class="Ar">file</var> has to be absolute.
        Ports must be specified in the form of
        &#x201C;<var class="Ar">category</var>/<var class="Ar">port</var>&#x201D;
        and <a class="Xr" href="sh.1-devel">sh(1)</a>-style comments are
        allowed. Multiple <code class="Fl">-f</code> <var class="Ar">file</var>
        arguments may be specified at once.</p>
  </dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="B"><a class="permalink" href="#B"><code class="Fl">-B</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specify which buildname to use. By default
      <var class="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This can be used
      to resume a previous build and use the same log and URL paths. Resuming a
      build will not retry built/failed/skipped/ignored packages.</dd>
  <dt id="b"><a class="permalink" href="#b"><code class="Fl">-b</code></a>
    <var class="Ar">branch</var></dt>
  <dd>Fetch binary packages from a binary package repository instead of building
      them. The <var class="Ar">branch</var> argument can be one of the
      following: <code class="Cm">latest</code>,
      <code class="Cm">quarterly</code>,
      <code class="Cm">release_</code><var class="Ar">X</var> (where
      <var class="Ar">X</var> is the minor version of a release, e.g.,
      &#x201C;0&#x201D;), or <var class="Ar">url</var>.
    <p class="Pp">With this option <code class="Nm">poudriere</code> will first
        try to fetch a binary package from the specified binary package
        repository.</p>
    <p class="Pp"><code class="Nm">poudriere</code> will only use packages
      that:</p>
    <ul class="Bl-bullet Bl-compact">
      <li id="pkg">come from a repository having the same or older version of
          <a class="permalink" href="#pkg"><b class="Sy">pkg</b></a>.</li>
      <li>do not have a locally fetched package already.</li>
      <li>are not IGNORED.</li>
      <li>match the expected local version.</li>
      <li>match the expected ABI.</li>
      <li>match the expected runtime and library dependencies.</li>
      <li id="CHECK_CHANGED_OPTIONS">match the expected OPTIONS when
          <a class="permalink" href="#CHECK_CHANGED_OPTIONS"><b class="Sy">CHECK_CHANGED_OPTIONS</b></a>
          is enabled (default: on).</li>
      <li>is NOT listed in <code class="Cm">PACKAGE_FETCH_BLACKLIST</code>.</li>
      <li>is NOT listed with <code class="Fl">-C</code>, or
          <code class="Fl">-c</code>, when <code class="Fl">-t</code> is
        used.</li>
    </ul>
    The <code class="Fl">-v</code> flag can be used to show these decisions
      during build. Specifing twice will show more details on why some are
      skipped.
    <p class="Pp" id="WARNING"><a class="permalink" href="#WARNING"><b class="Sy">WARNING</b></a>:
        <code class="Nm">poudriere</code> has no way of determining differences
        outside of the above list. That is, if the local ports framework, or
        port, has custom patches or special
        <a class="permalink" href="#WITH_FOO"><b class="Sy" id="WITH_FOO">WITH_FOO</b></a>
        knobs (not OPTIONS) then it is required to add its name into
        <b class="Sy">PACKAGE_FETCH_BLACKLIST</b>. Otherwise a package may be
        fetched and used that lacks the custom patch or knob.</p>
    <p class="Pp" id="PACKAGE_FETCH_BRANCH">See
        <a class="permalink" href="#PACKAGE_FETCH_BRANCH"><b class="Sy">PACKAGE_FETCH_BRANCH</b></a>,
        <a class="permalink" href="#PACKAGE_FETCH_URL"><b class="Sy" id="PACKAGE_FETCH_URL">PACKAGE_FETCH_URL</b></a>,
        <b class="Sy">PACKAGE_FETCH_BLACKLIST</b>, and
        <a class="permalink" href="#PACKAGE_FETCH_WHITELIST"><b class="Sy" id="PACKAGE_FETCH_WHITELIST">PACKAGE_FETCH_WHITELIST</b></a>
        in <span class="Pa">poudriere.conf.sample</span>. The entries in the
        lists will be matched against package names without versions.</p>
  </dd>
  <dt id="C"><a class="permalink" href="#C"><code class="Fl">-C</code></a></dt>
  <dd>Clean only the packages specified on the command line or in the file given
      by <code class="Fl">-f</code> <var class="Ar">file</var>. Implies
      <code class="Fl">-c</code> for <code class="Fl">-a</code>.</dd>
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a></dt>
  <dd>Clean <a class="permalink" href="#all"><i class="Em" id="all">all</i></a>
      previously built packages and logs.</dd>
  <dt id="F"><a class="permalink" href="#F"><code class="Fl">-F</code></a></dt>
  <dd>Fetch only from the original <var class="Va">MASTER_SITES</var>. Skip
      <span class="Ux">FreeBSD</span> mirrors.</dd>
  <dt id="I"><a class="permalink" href="#I"><code class="Fl">-I</code></a></dt>
  <dd>Advanced interactive mode.
    <p class="Pp">Leave the jail running with ports installed after building and
        testing. It is a convenient way to do some additional testing. See
        <a class="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a> to
        learn how to stop a running poudriere jail.</p>
    <p class="Pp">Similarly to <code class="Fl">-i</code>, the
        <code class="Fl">-I</code> flag will cause
        <a class="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a> to be installed in
        the jail.</p>
  </dd>
  <dt id="i"><a class="permalink" href="#i"><code class="Fl">-i</code></a></dt>
  <dd>Interactive mode.
    <p class="Pp">Open an interactive shell session in the jail after the build
        is done and before the clean-up. It is a convenient way to do some
        additional testing.</p>
    <p class="Pp">A local <a class="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a>
        repository configuration will be installed to
        <span class="No">${</span><var class="Va">LOCALBASE</var>}<span class="Pa">/etc/pkg/repos/local.conf</span>
        so that <a class="Xr" href="pkg.8-devel">pkg(8)</a> can be used with any
        existing packages built for the jail. The default
        <span class="Ux">FreeBSD</span> repository will be disabled by
      default.</p>
  </dd>
  <dt id="J"><a class="permalink" href="#J"><code class="Fl">-J</code></a>
    <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]</dt>
  <dd>Specify the number of jobs that will run in parallel for a bulk build. The
      optional second parameter, <var class="Ar">prebuildmaxjobs</var>, is the
      number of jobs used for the steps before the build, they are more IO bound
      than CPU bound, so you may want to use a different number. The default
      pre-build value is 1.25 times the value of the build value.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Run the bulk build on the jail named <var class="Ar">name</var>.</dd>
  <dt id="k"><a class="permalink" href="#k"><code class="Fl">-k</code></a></dt>
  <dd>Do not consider failures to be fatal when using
      <code class="Fl">-t</code>. Do not skip dependent ports on findings. This
      flag is automatically set when using <code class="Fl">-at</code>.</dd>
  <dt id="N"><a class="permalink" href="#N"><code class="Fl">-N</code></a></dt>
  <dd>Do not build a package repository when the build is completed.</dd>
  <dt id="NN"><a class="permalink" href="#NN"><code class="Fl">-NN</code></a></dt>
  <dd>Do not commit the package repository when the build is completed. This can
      be used to do a full test build but have the opportunity to delete it all
      rather than publish it. The packages will be stored in a
      <span class="Pa">.building</span> directory that can be removed manually,
      otherwise the next build will resume from that directory. Depends on
      <code class="Cm">ATOMIC_PACKAGE_REPOSITORY</code> being set to
      <a class="permalink" href="#yes"><b class="Sy" id="yes">yes</b></a>.</dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a></dt>
  <dd>Dry run. Show what would be done, but do not actually build or delete any
      packages.</dd>
  <dt id="O"><a class="permalink" href="#O"><code class="Fl">-O</code></a>
    <var class="Ar">overlay</var></dt>
  <dd>Specify an extra
      <a class="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a> tree
      to use as an overlay. Multiple <code class="Fl">-O</code>
      <var class="Ar">overlay</var> arguments may be specified to stack
    them.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specify on which ports <var class="Ar">tree</var> the bulk build will be
      done. (Default: &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt id="R"><a class="permalink" href="#R"><code class="Fl">-R</code></a></dt>
  <dd>Clean <var class="Va">RESTRICTED</var> packages after building.</dd>
  <dt id="r"><a class="permalink" href="#r"><code class="Fl">-r</code></a></dt>
  <dd>Recursively test all dependencies as well. This flag is automatically set
      when using <code class="Fl">-at</code>.</dd>
  <dt id="S"><a class="permalink" href="#S"><code class="Fl">-S</code></a></dt>
  <dd>Do not recursively rebuild packages affected by other packages requiring
      incremental rebuild. This may result in broken packages if the ones they
      depend on are updated, are not ABI-compatible, and were not properly
      <var class="Va">PORTREVISION</var> bumped.</dd>
  <dt id="T"><a class="permalink" href="#T"><code class="Fl">-T</code></a></dt>
  <dd>Try building <var class="Va">BROKEN</var> ports by defining
      <var class="Va">TRYBROKEN</var> for the build.</dd>
  <dt id="t"><a class="permalink" href="#t"><code class="Fl">-t</code></a></dt>
  <dd>Add some testing to the specified ports. Add <code class="Fl">-r</code> to
      recursively test all port dependencies as well. When used with
      <code class="Fl">-a</code> then <code class="Fl">-rk</code> are
    implied.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>Enable additional information to be shown during the build. Specify twice
      to enable debug output.</dd>
  <dt id="w"><a class="permalink" href="#w"><code class="Fl">-w</code></a></dt>
  <dd>Save <var class="Va">WRKDIR</var> on build failure. The
      <var class="Va">WRKDIR</var> will be tarred up into
      <span class="No">${</span><var class="Va">POUDRIERE_DATA</var>}<span class="Pa">/wrkdirs</span>.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build. See the
      <i class="Em">CUSTOMIZATION</i> section in
      <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> for examples of
      how this is used.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<dl class="Bl-tag">
  <dt id="POUDRIERE_INTERACTIVE_NO_INSTALL"><a class="permalink" href="#POUDRIERE_INTERACTIVE_NO_INSTALL"><code class="Ev">POUDRIERE_INTERACTIVE_NO_INSTALL</code></a></dt>
  <dd>If specified, the package is not installed in interactive mode.</dd>
  <dt id="TERM"><a class="permalink" href="#TERM"><code class="Ev">TERM</code></a></dt>
  <dd>Passed through for interactive modes.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<dl class="Bl-tag">
  <dt id="Example"><a class="permalink" href="#Example"><b class="Sy">Example
    1:</b></a> <span class="No">Starting a Bulk Build</span></dt>
  <dd>
    <p class="Pp">The following example starts a bulk build of two ports.</p>
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere bulk accessibility/sct www/firefox</code></pre>
    </div>
  </dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
    <a class="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
    <a class="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
    <a class="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
    <a class="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
    <a class="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
    <a class="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>,
    <a class="Xr" href="poudriere-queue.8-devel">poudriere-queue(8)</a>,
    <a class="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>,
    <a class="Xr" href="poudriere-testport.8-devel">poudriere-testport(8)</a>,
    <a class="Xr" href="poudriere-version.8-devel">poudriere-version(8)</a></p>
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
    <td class="foot-date">July 5, 2022</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
