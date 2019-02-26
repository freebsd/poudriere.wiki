### This page is auto-generated from src/bin/poudriere-pkgclean.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-PKGCLEAN(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-PKGCLEAN(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-pkgclean</code> &#x2014;
<div class="Nd" title="Nd">cleanup old or unwanted packages</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">pkgclean</code>
      <var class="Ar" title="Ar">subcommand</var>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">pkgclean</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]
      <var class="Ar" title="Ar">origin</var>
      [<div class="Op"><var class="Ar" title="Ar">origin2</var>
      [<div class="Op"><var class="Ar" title="Ar">...</var></div>]</div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command is used to delete all packages not specified to build.
<div class="Pp"></div>
Either a subcommand or a list of port origins must be supplied.
<h1 class="Sh" title="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#A"><code class="Fl" title="Fl" id="A">-A</code></a></dt>
  <dd>Remove all packages.</dd>
  <dt><a class="permalink" href="#a"><code class="Fl" title="Fl" id="a">-a</code></a></dt>
  <dd>Keep all known ports in the tree.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to keep. Ports
      must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed. Multiple <code class="Fl" title="Fl">-f</code>
      <var class="Ar" title="Ar">file</var> arguments may be specified at
    once.</dd>
</dl>
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Jail to use for the packages to inspect.</dd>
  <dt><a class="permalink" href="#J"><code class="Fl" title="Fl" id="J">-J</code></a>
    <var class="Ar" title="Ar">number</var></dt>
  <dd>This argument specifies how many <var class="Ar" title="Ar">number</var>
      jobs will run in parallel for gathering package information.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a></dt>
  <dd>Dry run, do not actually delete anything.</dd>
  <dt><a class="permalink" href="#N"><code class="Fl" title="Fl" id="N">-N</code></a></dt>
  <dd>Do not build package repository when done cleaning.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd>Specifies which ports <var class="Ar" title="Ar">tree</var> to use.</dd>
  <dt><a class="permalink" href="#R"><code class="Fl" title="Fl" id="R">-R</code></a></dt>
  <dd>Also clean restricted packages.</dd>
  <dt><a class="permalink" href="#y"><code class="Fl" title="Fl" id="y">-y</code></a></dt>
  <dd>Assume yes, do not confirm and just delete the files.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" title="Fl" id="v">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" title="Fl" id="z">-z</code></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd>SET to use for the packages to inspect.</dd>
</dl>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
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
