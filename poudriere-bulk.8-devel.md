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
<code class="Nm">poudriere bulk</code> &#x2014;
<div class="Nd">build a ready-to-export package tree</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere bulk</code></td>
    <td><code class="Fl">-a</code> <code class="Fl">-j</code>
      <var class="Ar">name</var> [<code class="Fl">-CcFIikNnRrSTtvw</code>]
      [<code class="Fl">-b</code> <var class="Ar">name</var>]
      [<code class="Fl">-B</code> <var class="Ar">name</var>]
      [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [[<code class="Fl">-O</code> <var class="Ar">overlay2</var>]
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
      [[<code class="Fl">-f</code> <var class="Ar">file2</var>]
      <var class="Ar">...</var>] <code class="Fl">-j</code>
      <var class="Ar">name</var> [<code class="Fl">-CcFIikNnRrSTtvw</code>]
      [<code class="Fl">-b</code> <var class="Ar">name</var>]
      [<code class="Fl">-B</code> <var class="Ar">name</var>]
      [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [[<code class="Fl">-O</code> <var class="Ar">overlay2</var>]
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
      [<code class="Fl">-CcFIikNnRrSTtvw</code>] [<code class="Fl">-b</code>
      <var class="Ar">name</var>] [<code class="Fl">-B</code>
      <var class="Ar">name</var>] [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]]
      [<code class="Fl">-O</code> <var class="Ar">overlay</var>
      [[<code class="Fl">-O</code> <var class="Ar">overlay2</var>]
      <var class="Ar">...</var>]] [<code class="Fl">-p</code>
      <var class="Ar">tree</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>] <var class="Ar">origin</var>
      [<var class="Ar">origin2 ...</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command makes a ready-to-export package tree, and fills it with binary
  packages built from a given list of ports. During the build, hit
  <code class="Ic">^T</code> to send <code class="Dv">SIGINFO</code> and show
  stats and progress about the build.
<p class="Pp">See the <i class="Em">FLAVORS</i> section in
    <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> for supported
    flavors syntax.</p>
<p class="Pp">See the <i class="Em">CUSTOMIZATION</i> section in
    <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> to learn how to
    build binary packages with options that differ from defaults.</p>
<p class="Pp"><code class="Nm">poudriere</code> will disable make jobs for
    packages not listed in <b class="Sy">ALLOW_MAKE_JOBS_PACKAGES</b>, unless
    <b class="Sy">ALLOW_MAKE_JOBS</b> is set in
    <span class="Pa">poudriere.conf</span>. The number of jobs can be controlled
    in <span class="Pa">make.conf</span> with the
    <a class="Xr" href="ports.7-devel">ports(7)</a> flags
    <b class="Sy">MAKE_JOBS_NUMBER</b> and
    <b class="Sy">MAKE_JOBS_NUMBER_LIMIT</b>. Beware that there is no global job
    control so each builder created from <code class="Fl">-J</code> (or the
    default <b class="Sy">PARALLEL_JOBS</b>) will spawn as many jobs as the
    ports framework allows.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" id="a">-a</code></a></dt>
  <dd>Build all ports in the tree with all flavors.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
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
  <dt><a class="permalink" href="#B"><code class="Fl" id="B">-B</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specify which buildname to use. By default
      <var class="Ar">YYYY-MM-DD_HH:MM:SS</var> will be used. This can be used
      to resume a previous build and use the same log and URL paths. Resuming a
      build will not retry built/failed/skipped/ignored packages.</dd>
  <dt><a class="permalink" href="#b"><code class="Fl" id="b">-b</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specify the <var class="Ar">name</var> of the binary package branch to use
      to prefetch packages. Should be &#x201C;latest&#x201D;,
      &#x201C;quarterly&#x201D;, &#x201C;release_*&#x201D;, or
      <var class="Ar">url</var>. With this option poudriere will first try to
      fetch from the binary package repository specified the binary package
      prior to do the sanity check if the package does not already exist.
    <p class="Pp"><code class="Nm">poudriere</code> will only use packages
      that:</p>
    <ul class="Bl-bullet Bl-compact">
      <li>come from a repository having the same or older version of
          <b class="Sy">pkg</b>.</li>
      <li>do not have a locally fetched package already.</li>
      <li>are not IGNORED.</li>
      <li>match the expected local version.</li>
      <li>match the expected ABI.</li>
      <li>match the expected runtime and library dependencies.</li>
      <li>match the expected OPTIONS when
          <code class="Cm">CHECK_CHANGED_OPTIONS</code> is enabled (default:
          on).</li>
      <li>The package is NOT listed in
          <code class="Cm">PACKAGE_FETCH_BLACKLIST</code></li>
      <li>The package is NOT listed with <code class="Fl">-C</code>, or
          <code class="Fl">-c</code>, when <code class="Fl">-t</code> is
        used.</li>
    </ul>
    The <code class="Fl">-v</code> flag can be used to show these decisions
      during build. Specifing twice will show more details on why some are
      skipped.
    <p class="Pp">!!</p>
    <p class="Pp"><code class="Nm">poudriere</code> has no way of determining
        differences outside of the above list. That is, if the local ports
        framework, or port, has custom patches or special
        <b class="Sy">WITH_FOO</b> knobs (not OPTIONS) then it is required to
        add its name into <b class="Sy">PACKAGE_FETCH_BLACKLIST</b>. Otherwise a
        package may be fetched and used that lacks the custom patch or knob.</p>
    <p class="Pp">!!</p>
    <p class="Pp">See <b class="Sy">PACKAGE_FETCH_BRANCH</b>,
        <b class="Sy">PACKAGE_FETCH_URL</b>,
        <b class="Sy">PACKAGE_FETCH_BLACKLIST</b>, and
        <b class="Sy">PACKAGE_FETCH_WHITELIST</b> in
        <span class="Pa">poudriere.conf.sample</span>. The entries in the lists
        will be matched against package names without versions.</p>
  </dd>
  <dt><a class="permalink" href="#C"><code class="Fl" id="C">-C</code></a></dt>
  <dd>Clean only the packages specified on the command line or in the file given
      by <code class="Fl">-f</code> <var class="Ar">file</var>. Implies
      <code class="Fl">-c</code> for <code class="Fl">-a</code>.</dd>
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a></dt>
  <dd>Clean <i class="Em">all</i> previously built packages and logs.</dd>
  <dt><a class="permalink" href="#F"><code class="Fl" id="F">-F</code></a></dt>
  <dd>Fetch only from the original <var class="Va">MASTER_SITES</var>. Skip
      <span class="Ux">FreeBSD</span> mirrors.</dd>
  <dt><a class="permalink" href="#I"><code class="Fl" id="I">-I</code></a></dt>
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
  <dt><a class="permalink" href="#i"><code class="Fl" id="i">-i</code></a></dt>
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
  <dt><a class="permalink" href="#J"><code class="Fl" id="J">-J</code></a>
    <var class="Ar">maxjobs</var>[<code class="Cm">:</code><var class="Ar">prebuildmaxjobs</var>]</dt>
  <dd>Specify the number of jobs that will run in parallel for a bulk build. The
      optional second parameter, <var class="Ar">prebuildmaxjobs</var>, is the
      number of jobs used for the steps before the build, they are more IO bound
      than CPU bound, so you may want to use a different number. The default
      pre-build value is 1.25 times the value of the build value.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Run the bulk build on the jail named <var class="Ar">name</var>.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" id="k">-k</code></a></dt>
  <dd>Do not consider failures to be fatal when using
      <code class="Fl">-t</code>. Do not skip dependent ports on findings. This
      flag is automatically set when using <code class="Fl">-at</code>.</dd>
  <dt><a class="permalink" href="#N"><code class="Fl" id="N">-N</code></a></dt>
  <dd>Do not build a package repository when the build is completed.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>Dry run. Show what would be done, but do not actually build or delete any
      packages.</dd>
  <dt><a class="permalink" href="#O"><code class="Fl" id="O">-O</code></a>
    <var class="Ar">overlay</var></dt>
  <dd>Specify an extra ports tree to use as an overlay. Multiple
      <code class="Fl">-O</code> <var class="Ar">overlay</var> arguments may be
      specified to stack them.
    <p class="Pp">These overlays should be setup with
        <a class="Xr" href="poudriere-ports(8).1-devel">poudriere-ports(8)</a>.</p>
  </dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specify on which ports <var class="Ar">tree</var> the bulk build will be
      done. (Default: &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt><a class="permalink" href="#R"><code class="Fl" id="R">-R</code></a></dt>
  <dd>Clean <var class="Va">RESTRICTED</var> packages after building.</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" id="r">-r</code></a></dt>
  <dd>Recursively test all dependencies as well. This flag is automatically set
      when using <code class="Fl">-at</code>.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" id="S">-S</code></a></dt>
  <dd>Do not recursively rebuild packages affected by other packages requiring
      incremental rebuild. This may result in broken packages if the ones they
      depend on are updated, are not ABI-compatible, and were not properly
      <var class="Va">PORTREVISION</var> bumped.</dd>
  <dt><a class="permalink" href="#T"><code class="Fl" id="T">-T</code></a></dt>
  <dd>Try building <var class="Va">BROKEN</var> ports by defining
      <var class="Va">TRYBROKEN</var> for the build.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" id="t">-t</code></a></dt>
  <dd>Add some testing to the specified ports. Add <code class="Fl">-r</code> to
      recursively test all port dependencies as well. When used with
      <code class="Fl">-a</code> then <code class="Fl">-rk</code> are
    implied.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" id="v">-v</code></a></dt>
  <dd>Enable additional information to be shown during the build. Specify twice
      to enable debug output.</dd>
  <dt><a class="permalink" href="#w"><code class="Fl" id="w">-w</code></a></dt>
  <dd>Save <var class="Va">WRKDIR</var> on build failure. The
      <var class="Va">WRKDIR</var> will be tarred up into
      <span class="No">${</span><var class="Va">POUDRIERE_DATA</var>}<span class="Pa">/wrkdirs</span>.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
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
  <dt><a class="permalink" href="#POUDRIERE_INTERACTIVE_NO_INSTALL"><code class="Ev" id="POUDRIERE_INTERACTIVE_NO_INSTALL">POUDRIERE_INTERACTIVE_NO_INSTALL</code></a></dt>
  <dd>If specified, the package is not installed in interactive mode.</dd>
  <dt><a class="permalink" href="#TERM"><code class="Ev" id="TERM">TERM</code></a></dt>
  <dd>Passed through for interactive modes.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<dl class="Bl-tag">
  <dt><b class="Sy">Example 1:</b> <span class="No">Starting a Bulk
    Build</span></dt>
  <dd>
    <p class="Pp">The following example starts a bulk build of two ports.</p>
    <div class="Bd Pp Bd-indent">
    <pre>
<code class="Li">#
</code> <code class="Ic">poudriere bulk accessibility/sct www/firefox
</code>
    </pre>
    </div>
  </dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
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
  <a class="Xr" href="poudriere-version.8-devel">poudriere-version(8)</a>
</section>
<section class="Sh">
<h1 class="Sh" id="AUTHORS"><a class="permalink" href="#AUTHORS">AUTHORS</a></h1>
<span class="An">Baptiste Daroussin</span> &#x27E8;bapt@FreeBSD.org&#x27E9;
<br/>
<span class="An">Bryan Drewery</span> &#x27E8;bdrewery@FreeBSD.org&#x27E9;
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">August 13, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
