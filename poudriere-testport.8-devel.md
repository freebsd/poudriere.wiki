### This page is auto-generated from src/man/poudriere-testport.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-TESTPORT(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-TESTPORT(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere testport</code> &#x2014;
    <span class="Nd">test a given port's build</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere testport</code></td>
    <td>[<var class="Ar">options</var>] [<code class="Fl">-o</code>]
      <var class="Ar">origin</var></td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">The specified port will be tested for build and packaging
    problems. All missing dependencies will first be built in parallel.
    <code class="Ev">TRYBROKEN=yes</code> is automatically defined in the
    environment to test ports marked as <code class="Ev">BROKEN</code>. See
    <a class="Sx" href="#FLAVORS">FLAVORS</a> in
    <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> for supported
    FLAVORS syntax.</p>
<p class="Pp">One port origin must be specified.</p>
<p class="Pp"><code class="Nm">poudriere</code> will allow make jobs for the
    port being tested. See
    <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a> for more
    details on make jobs.</p>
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
    <var class="Ar">name</var></dt>
  <dd>Specify the <var class="Ar">name</var> of the binary package branch to use
      to prefetch packages. Should be &quot;latest&quot;, &quot;quarterly&quot;,
      &quot;release_*&quot;, or <var class="Ar">url</var>.
    <p class="Pp">See
        <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a> for
        further details.</p>
  </dd>
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a></dt>
  <dd>Run make config for the given port.</dd>
  <dt id="I"><a class="permalink" href="#I"><code class="Fl">-I</code></a></dt>
  <dd>Advanced Interactive mode. Leaves jail running with port installed after
      test. When done with the jail you will need to manually shut it down:
    <div class="Bd Bd-indent"><code class="Li">poudriere jail -k -j
      JAILNAME</code></div>
    . As with <code class="Fl">-i</code> this will install a
      <a class="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a> file for
      <a class="Xr" href="pkg.8-devel">pkg(8)</a> usage.</dd>
  <dt id="i"><a class="permalink" href="#i"><code class="Fl">-i</code></a></dt>
  <dd>Interactive mode. Enter jail for interactive testing and automatically
      cleanup when done. A local
      <a class="Xr" href="pkg.conf.5-devel">pkg.conf(5)</a> repository
      configuration will be installed to
      <span class="Pa">LOCALBASE/etc/pkg/repos/local.conf</span> so that
      <a class="Xr" href="pkg.8-devel">pkg(8)</a> can be used with any existing
      packages built for the jail. The <span class="Ux">FreeBSD</span>
      repository will be disabled by default.</dd>
  <dt id="J"><a class="permalink" href="#J"><code class="Fl">-J</code></a>
    <var class="Ar">number[:number]</var></dt>
  <dd>This argument specifies how many <var class="Ar">number</var> jobs will
      run in parallel for building the dependencies. The optional second
      <var class="Ar">number</var> is the number of jobs used for the steps
      before the build, they are more IO bound than CPU bound, so you may want
      to use a different number. The default pre-build value is 1.25 times the
      value of the build value.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Runs only inside the jail named <var class="Ar">name</var>.</dd>
  <dt id="k"><a class="permalink" href="#k"><code class="Fl">-k</code></a></dt>
  <dd>Do not consider failures as fatal. Find all failures.</dd>
  <dt id="N"><a class="permalink" href="#N"><code class="Fl">-N</code></a></dt>
  <dd>Do not build package repository when build of dependencies is
    completed.</dd>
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
  <dt id="o"><a class="permalink" href="#o"><code class="Fl">-o</code></a>
    <var class="Ar">origin</var></dt>
  <dd>Specifies an origin in the ports tree.</dd>
  <dt id="P"><a class="permalink" href="#P"><code class="Fl">-P</code></a></dt>
  <dd>Use custom prefix.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specifies which ports <var class="Ar">tree</var> to use. (Default:
      &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt id="S"><a class="permalink" href="#S"><code class="Fl">-S</code></a></dt>
  <dd>Do not recursively rebuild packages affected by other packages requiring
      incremental rebuild. This may result in broken packages if the ones they
      depend on are updated, are not ABI-compatible, and were not properly
      <a class="permalink" href="#PORTREVISION"><b class="Sy" id="PORTREVISION">PORTREVISION</b></a>
      bumped.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt id="w"><a class="permalink" href="#w"><code class="Fl">-w</code></a></dt>
  <dd>Save WRKDIR on build failure. The WRKDIR will be tarred up into
      <a class="permalink" href="#$_POUDRIERE_DATA_/wrkdirs"><b class="Sy" id="$_POUDRIERE_DATA_/wrkdirs">${POUDRIERE_DATA}/wrkdirs</b></a>.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build. See
      <a class="Sx" href="#CUSTOMIZATION">CUSTOMIZATION</a> in
      <a class="Xr" href="poudriere.8-devel">poudriere(8)</a> for examples of
      how this is used.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<dl class="Bl-tag">
  <dt id="POUDRIERE_INTERACTIVE_NO_INSTALL"><a class="permalink" href="#POUDRIERE_INTERACTIVE_NO_INSTALL"><code class="Ev">POUDRIERE_INTERACTIVE_NO_INSTALL</code></a></dt>
  <dd>If specified, the package is not installed in interactive mode.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
    <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
    <a class="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
    <a class="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
    <a class="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
    <a class="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
    <a class="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
    <a class="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>,
    <a class="Xr" href="poudriere-queue.8-devel">poudriere-queue(8)</a>,
    <a class="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>,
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
    <td class="foot-date">April 29, 2022</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
