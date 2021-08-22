### This page is auto-generated from src/man/poudriere-options.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-OPTIONS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-OPTIONS(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm">poudriere options</code> &#x2014;
<div class="Nd">configure the options for a given port</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere options</code></td>
    <td>[<var class="Ar">options</var>] <code class="Fl">-f</code>
      <var class="Ar">file</var></td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere options</code></td>
    <td>[<var class="Ar">options</var>] <var class="Ar">origin</var>
      [<var class="Ar">origin2</var> [<var class="Ar">...</var>]]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command configures the options for a given port.
<p class="Pp">Either a file containing a list of port origins must be supplied
    with the <code class="Fl">-f</code> <var class="Ar">file</var> option or a
    list of port origins must be supplied on the command line.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
This command accepts the following options:
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" id="a">-a</code></a>
    <var class="Ar">architecture</var></dt>
  <dd>Specifies which <var class="Ar">architecture</var> of FreeBSD to use to
      show options. (Default: the one of jail
    <var class="Ar">jailname</var>)</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" id="C">-C</code></a></dt>
  <dd>Use 'config-conditional' target, which will only bring up the dialog on
      new options for the given ports. (This is the default)</dd>
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a></dt>
  <dd>Use 'config' target, which will always show the dialog for the given
      ports.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to configure.
      Ports must be specified in the form <var class="Ar">category/port</var>
      and shell-style comments are allowed.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">jailname</var></dt>
  <dd>If given, configure the options only for the given jail.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>Do not be recursive</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">portstree</var></dt>
  <dd>Run the configuration inside the given ports tree. (Default:
      &#x201C;<code class="Li">default</code>&#x201D;)</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" id="r">-r</code></a></dt>
  <dd>Remove port options instead of configuring them</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" id="s">-s</code></a></dt>
  <dd>Show port options instead of configuring them</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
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
  <dt><a class="permalink" href="#TERM"><code class="Ev" id="TERM">TERM</code></a></dt>
  <dd>Passed through for interactive config editing.</dd>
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
    <td class="foot-date">April 26, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
