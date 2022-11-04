### This page is auto-generated from src/man/poudriere-logclean.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-LOGCLEAN(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-LOGCLEAN(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere logclean</code> &#x2014;
    <span class="Nd">cleanup old logfiles</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere logclean</code></td>
    <td><var class="Ar">subcommand</var> [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command will cleanup old logfiles.</p>
<p class="Pp">One <var class="Ar">subcommand</var> must be supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a></dt>
  <dd>Remove all logfiles matching the filter.</dd>
  <dt><var class="Ar">days</var></dt>
  <dd>How many days old of logfiles to keep matching the filter.</dd>
  <dt id="N"><a class="permalink" href="#N"><code class="Fl">-N</code></a>
    <var class="Ar">count</var></dt>
  <dd>How many logfiles to keep matching the filter per jail/tree/set
      combination.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar">name</var> of the jail to filter by.</dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a></dt>
  <dd>Dry run, do not actually delete anything.</dd>
  <dt id="B"><a class="permalink" href="#B"><code class="Fl">-B</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies which buildname to match on. May be a glob.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specifies which ports <var class="Ar">tree</var> to use. (Default:
      &#x201C;<code class="Li">default</code>&#x201D;) This can be specified
      multiple times to consider multiple trees.</dd>
  <dt id="y"><a class="permalink" href="#y"><code class="Fl">-y</code></a></dt>
  <dd>Assume yes, do not confirm and just delete the files.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to filter builds by. Use
      <a class="permalink" href="#0"><b class="Sy" id="0">0</b></a> to match on
      empty SET.</dd>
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
