### This page is auto-generated from src/man/poudriere-distclean.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-DISTCLEAN(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-DISTCLEAN(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere distclean</code> &#x2014;
    <span class="Nd">cleanup old distfiles</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere distclean</code></td>
    <td><var class="Ar">subcommand</var> [<var class="Ar">options</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere distclean</code></td>
    <td>[<var class="Ar">options</var>] <var class="Ar">origin</var>
      [<var class="Ar">origin2 ...</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command will cleanup old distfiles.</p>
<p class="Pp">Either a subcommand or a list of port origins must be
  supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a></dt>
  <dd>Clean all ports in the tree.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
    <var class="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to clean. Ports
      must be specified in the form <var class="Ar">category/port</var> and
      shell-style comments are allowed. Multiple <code class="Fl">-f</code>
      <var class="Ar">file</var> arguments may be specified at once.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="J"><a class="permalink" href="#J"><code class="Fl">-J</code></a>
    <var class="Ar">number</var></dt>
  <dd>This argument specifies how many <var class="Ar">number</var> jobs will
      run in parallel for gathering distfile information.</dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a></dt>
  <dd>Dry run, do not actually delete anything.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specifies which ports <var class="Ar">tree</var> to use. This can be
      specified multiple times to consider multiple tress. The default ports
      tree is &#x201C;<code class="Li">default</code>&#x201D;.</dd>
  <dt id="y"><a class="permalink" href="#y"><code class="Fl">-y</code></a></dt>
  <dd>Assume yes, do not confirm and just delete the files.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
    <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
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
    <td class="foot-date">April 26, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
