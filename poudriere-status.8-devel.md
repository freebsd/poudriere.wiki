### This page is auto-generated from src/bin/poudriere-status.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-STATUS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-STATUS(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-status</code> &#x2014;
<div class="Nd" title="Nd">Show status of current and previous builds.</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">status</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command shows status of current and previous builds. The
  <code class="Nm" title="Nm">status</code> command sorts by SETNAME, PORTSTREE,
  JAILNAME and then BUILDNAME.
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" title="Fl" id="a">-a</code></a></dt>
  <dd>Show all builds, not just latest. This implies
      <code class="Fl" title="Fl">-f</code>.</dd>
  <dt><a class="permalink" href="#b"><code class="Fl" title="Fl" id="b">-b</code></a></dt>
  <dd>Show details about what each builder for the matched builds are
    doing.</dd>
  <dt><a class="permalink" href="#B"><code class="Fl" title="Fl" id="B">-B</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Specifies which buildname to match on. This supports shell globbing.
      Defaults to &quot;latest&quot;. Specifying this implies the
      <code class="Fl" title="Fl">-f</code> flag.</dd>
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a></dt>
  <dd>Show a more compact output and do not include some columns.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a></dt>
  <dd>Show finished builds, not just currently running. This is implied by the
      <code class="Fl" title="Fl">-a</code>,
      <code class="Fl" title="Fl">-B</code> and
      <code class="Fl" title="Fl">-r</code> flags.</dd>
  <dt><a class="permalink" href="#H"><code class="Fl" title="Fl" id="H">-H</code></a></dt>
  <dd>Do not print headers and separate fields by a single tab instead of
      arbitrary white space.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar" title="Ar">name</var> of the jail to filter
      by.</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" title="Fl" id="l">-l</code></a></dt>
  <dd>Show logs instead of URL.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd>This flag specifies which ports <var class="Ar" title="Ar">tree</var> to
      filter builds by.</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" title="Fl" id="r">-r</code></a></dt>
  <dd>Show build results. This implies the <code class="Fl" title="Fl">-f</code>
      flag.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" title="Fl" id="z">-z</code></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd>This specifies which SET to filter builds by. Use
      <b class="Sy" title="Sy">0</b> to match on empty SET.</dd>
</dl>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-queue.8-devel">poudriere-queue(8)</a>,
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
