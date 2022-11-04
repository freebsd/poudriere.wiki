### This page is auto-generated from src/bin/poudriere-queue.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-QUEUE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-QUEUE(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">poudriere-queue</code> &#x2014;
    <span class="Nd">queue poudriere commands</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td>[<var class="Ar">poudriere-options</var>] <code class="Cm">queue</code>
      <var class="Ar">command</var> [<var class="Ar">command-options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command allows a non-root user to queue
    <code class="Nm">poudriere-queue</code> commands. It is currently
    <a class="permalink" href="#EXPERIMENTAL"><b class="Sy" id="EXPERIMENTAL">EXPERIMENTAL</b></a>.
    Using it requires starting
    <a class="permalink" href="#poudriered"><b class="Sy" id="poudriered">poudriered</b></a>
    via the provided rc script.</p>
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
    <td class="foot-date">March 8, 2018</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
