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
<p class="Pp"><code class="Nm">poudriere pkgclean</code> &#x2014;
    <span class="Nd">cleanup old or unwanted packages</span></p>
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
<p class="Pp">This command is used to delete all packages not specified to
    build. By default packages
    <a class="permalink" href="#not"><i class="Em" id="not">not listed</i></a>
    will be deleted; Listed packages, and their dependencies, will be kept.</p>
<p class="Pp">If <code class="Fl">-C</code> is specified then packages listed on
    the command line will be deleted rather than kept. Their orphaned
    dependencies will not be deleted. A second run with a full list of wanted
    packages is needed to cleanup orphaned dependencies.</p>
<p class="Pp">Either a subcommand or a list of port origins must be
  supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="A"><a class="permalink" href="#A"><code class="Fl">-A</code></a></dt>
  <dd>Remove all packages.</dd>
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a></dt>
  <dd>Keep all known ports in the tree.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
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
  <dt id="C"><a class="permalink" href="#C"><code class="Fl">-C</code></a></dt>
  <dd>Delete the listed packages rather than keep them. This can be used to
      delete specific packages that need to be rebuilt while keeping them in the
      port list file. <code class="Fl">-r</code> can be specified to delete
      reverse dependencies as well.</dd>
  <dt id="J"><a class="permalink" href="#J"><code class="Fl">-J</code></a>
    <var class="Ar">number</var></dt>
  <dd>This argument specifies how many <var class="Ar">number</var> jobs will
      run in parallel for gathering package information.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Jail to use for the packages to inspect.</dd>
  <dt id="N"><a class="permalink" href="#N"><code class="Fl">-N</code></a></dt>
  <dd>Do not build package repository when done cleaning.</dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a></dt>
  <dd>Dry run, do not actually delete anything.</dd>
  <dt id="O"><a class="permalink" href="#O"><code class="Fl">-O</code></a>
    <var class="Ar">overlay</var></dt>
  <dd>Specify an extra ports tree to use as an overlay. Multiple
      <code class="Fl">-O</code> <var class="Ar">overlay</var> arguments may be
      specified to stack them.
    <p class="Pp">These overlays should be setup with
        <a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>.</p>
  </dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>Specifies which ports <var class="Ar">tree</var> to use. (Default:
      &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt id="r"><a class="permalink" href="#r"><code class="Fl">-r</code></a></dt>
  <dd>When <code class="Fl">-C</code> is specified then all reverse dependencies
      will be deleted as well. This can be used to later force rebuild anything
      depending on the listed packages.</dd>
  <dt id="R"><a class="permalink" href="#R"><code class="Fl">-R</code></a></dt>
  <dd>Also clean restricted packages.</dd>
  <dt id="u"><a class="permalink" href="#u"><code class="Fl">-u</code></a></dt>
  <dd>Force rebuilding and signing the repo, even if no change was made.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>This will show more information during the build. Specify twice to enable
      debug output.</dd>
  <dt id="y"><a class="permalink" href="#y"><code class="Fl">-y</code></a></dt>
  <dd>Assume yes, do not confirm and just delete the files.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>SET to use for the packages to inspect.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="poudriere.8">poudriere(8)</a>,
    <a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>,
    <a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-image.8">poudriere-image(8)</a>,
    <a class="Xr" href="poudriere-jail.8">poudriere-jail(8)</a>,
    <a class="Xr" href="poudriere-logclean.8">poudriere-logclean(8)</a>,
    <a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>,
    <a class="Xr" href="poudriere-queue.8">poudriere-queue(8)</a>,
    <a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>,
    <a class="Xr" href="poudriere-testport.8">poudriere-testport(8)</a>,
    <a class="Xr" href="poudriere-version.8">poudriere-version(8)</a></p>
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
    <td class="foot-date">June 6, 2022</td>
    <td class="foot-os">FreeBSD 15.0-CURRENT</td>
  </tr>
</table>
