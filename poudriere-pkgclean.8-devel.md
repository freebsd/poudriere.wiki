### This page is auto-generated from src/man/poudriere-pkgclean.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-PKGCLEAN(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-PKGCLEAN(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm">poudriere pkgclean</code> &#x2014;
<div class="Nd">cleanup old or unwanted packages</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere pkgclean</code></td>
    <td><var class="Ar">subcommand</var> [<var class="Ar">options</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere pkgclean</code></td>
    <td>[<var class="Ar">options</var>] <var class="Ar">origin</var>
      [<var class="Ar">origin2</var> [<var class="Ar">...</var>]]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command is used to delete all packages not specified to build.
<p class="Pp">Either a subcommand or a list of port origins must be
  supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#A"><code class="Fl" id="A">-A</code></a></dt>
  <dd>Remove all packages.</dd>
  <dt><a class="permalink" href="#a"><code class="Fl" id="a">-a</code></a></dt>
  <dd>Keep all known ports in the tree.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to keep. Ports
      must be specified in the form <var class="Ar">category/port</var> and
      shell-style comments are allowed. Multiple <code class="Fl">-f</code>
      <var class="Ar">file</var> arguments may be specified at once.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#J"><code class="Fl" id="J">-J</code></a>
    <var class="Ar">number</var></dt>
  <dd>This argument specifies how many <var class="Ar">number</var> jobs will
      run in parallel for gathering package information.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Jail to use for the packages to inspect.</dd>
  <dt><a class="permalink" href="#N"><code class="Fl" id="N">-N</code></a></dt>
  <dd>Do not build package repository when done cleaning.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>Dry run, do not actually delete anything.</dd>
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
  <dd>Specifies which ports <var class="Ar">tree</var> to use. (Default:
      &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt><a class="permalink" href="#R"><code class="Fl" id="R">-R</code></a></dt>
  <dd>Also clean restricted packages.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" id="v">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt><a class="permalink" href="#y"><code class="Fl" id="y">-y</code></a></dt>
  <dd>Assume yes, do not confirm and just delete the files.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>SET to use for the packages to inspect.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
  <a class="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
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
    <td class="foot-date">July 28, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
