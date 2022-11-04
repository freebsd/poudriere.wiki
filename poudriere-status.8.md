### This page is auto-generated from src/bin/poudriere-status.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-STATUS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-STATUS(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere-status</code> &#x2014;
    <span class="Nd">Show status of current and previous builds.</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td>[<var class="Ar">poudriere-options</var>] <code class="Cm">status</code>
      [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command shows status of current and previous builds. The
    <code class="Nm">status</code> command sorts by SETNAME, PORTSTREE, JAILNAME
    and then BUILDNAME.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a></dt>
  <dd>Show all builds, not just latest. This implies
    <code class="Fl">-f</code>.</dd>
  <dt id="b"><a class="permalink" href="#b"><code class="Fl">-b</code></a></dt>
  <dd>Show details about what each builder for the matched builds are
    doing.</dd>
  <dt id="B"><a class="permalink" href="#B"><code class="Fl">-B</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies which buildname to match on. This supports shell globbing.
      Defaults to &quot;latest&quot;. Specifying this implies the
      <code class="Fl">-f</code> flag.</dd>
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a></dt>
  <dd>Show a more compact output and do not include some columns.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a></dt>
  <dd>Show finished builds, not just currently running. This is implied by the
      <code class="Fl">-a</code>, <code class="Fl">-B</code> and
      <code class="Fl">-r</code> flags.</dd>
  <dt id="H"><a class="permalink" href="#H"><code class="Fl">-H</code></a></dt>
  <dd>Do not print headers and separate fields by a single tab instead of
      arbitrary white space.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar">name</var> of the jail to filter by.</dd>
  <dt id="l"><a class="permalink" href="#l"><code class="Fl">-l</code></a></dt>
  <dd>Show logs instead of URL.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>This flag specifies which ports <var class="Ar">tree</var> to filter
      builds by.</dd>
  <dt id="r"><a class="permalink" href="#r"><code class="Fl">-r</code></a></dt>
  <dd>Show build results. This implies the <code class="Fl">-f</code> flag.</dd>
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
<p class="Pp"><a class="Xr" href="poudriere.8">poudriere(8)</a>,
    <a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>,
    <a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-image.8">poudriere-image(8)</a>,
    <a class="Xr" href="poudriere-jail.8">poudriere-jail(8)</a>,
    <a class="Xr" href="poudriere-logclean.8">poudriere-logclean(8)</a>,
    <a class="Xr" href="poudriere-options.8">poudriere-options(8)</a>,
    <a class="Xr" href="poudriere-pkgclean.8">poudriere-pkgclean(8)</a>,
    <a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>,
    <a class="Xr" href="poudriere-queue.8">poudriere-queue(8)</a>,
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
    <td class="foot-date">March 8, 2018</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
