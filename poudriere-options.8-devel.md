### This page is auto-generated from src/bin/poudriere-options.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-OPTIONS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-OPTIONS(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-options</code> &#x2014;
<div class="Nd" title="Nd">configure the options for a given port</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">options</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]
      <code class="Fl" title="Fl">-f</code>
      <var class="Ar" title="Ar">file</var></td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">options</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]
      <var class="Ar" title="Ar">origin</var>
      [<div class="Op"><var class="Ar" title="Ar">origin2</var>
      [<div class="Op"><var class="Ar" title="Ar">...</var></div>]</div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command configures the options for a given port.
<div class="Pp"></div>
Either a file containing a list of port origins must be supplied with the
  <code class="Fl" title="Fl">-f</code> <var class="Ar" title="Ar">file</var>
  option or a list of port origins must be supplied on the command line.
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
This command accepts the following options:
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" title="Fl" id="a">-a</code></a>
    <var class="Ar" title="Ar">architecture</var></dt>
  <dd>Specifies which <var class="Ar" title="Ar">architecture</var> of FreeBSD
      to use to show options. (Default: the one of jail
      <var class="Ar" title="Ar">jailname</var> )</dd>
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a></dt>
  <dd>Use 'config' target, which will always show the dialog for the given
      ports.</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" title="Fl" id="C">-C</code></a></dt>
  <dd>Use 'config-conditional' target, which will only bring up the dialog on
      new options for the given ports. (This is the default)</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">file</var></dt>
  <dd>Absolute path to a file which contains the list of ports to configure.
      Ports must be specified in the form
      <var class="Ar" title="Ar">category/port</var> and shell-style comments
      are allowed.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">jailname</var></dt>
  <dd>If given, configure the options only for the given jail.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">portstree</var></dt>
  <dd>Run the configuration inside the given ports tree (by default uses
      default)</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a></dt>
  <dd>Do not be recursive</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" title="Fl" id="r">-r</code></a></dt>
  <dd>Remove port options instead of configuring them</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" title="Fl" id="s">-s</code></a></dt>
  <dd>Show port options instead of configuring them</dd>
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
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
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
    <td class="foot-date">March 8, 2018</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
