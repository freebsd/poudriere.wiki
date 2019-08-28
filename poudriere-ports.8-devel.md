### This page is auto-generated from src/bin/poudriere-ports.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-PORTS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-PORTS(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm">poudriere-ports</code> &#x2014;
<div class="Nd">manage ports trees</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td>[<var class="Ar">poudriere-options</var>] <code class="Cm">ports</code>
      <var class="Ar">subcommand</var> [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command provides management of different ports trees which will be used by
  <code class="Nm">poudriere</code>.
<p class="Pp">One subcommand must be supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a></dt>
  <dd>Creates a ports tree.</dd>
  <dt><a class="permalink" href="#d"><code class="Fl" id="d">-d</code></a></dt>
  <dd>Deletes a ports tree.</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" id="l">-l</code></a></dt>
  <dd>List all available ports trees.</dd>
  <dt><a class="permalink" href="#u"><code class="Fl" id="u">-u</code></a></dt>
  <dd>Update a ports tree.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
Except for <code class="Fl">-l</code>, all of the subcommands require the
  <code class="Fl">-p</code> switch (see below).
<dl class="Bl-tag">
  <dt><a class="permalink" href="#B"><code class="Fl" id="B">-B</code></a>
    <var class="Ar">branch</var></dt>
  <dd>Specifies which <var class="Ar">branch</var> to checkout when using the
      <code class="Cm">svn</code> or <code class="Cm">git</code> methods.
      (Default: &#x201C;head/master&#x201D;)</dd>
  <dt><a class="permalink" href="#F"><code class="Fl" id="F">-F</code></a></dt>
  <dd>When used with <code class="Fl">-c</code>, only create the needed file
      systems (for ZFS) and directories, but do not populate them.</dd>
  <dt><a class="permalink" href="#M"><code class="Fl" id="M">-M</code></a>
    <var class="Ar">mountpoint</var></dt>
  <dd>Path to the source of a ports tree.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">filesystem</var></dt>
  <dd>The name of the <var class="Ar">filesystem</var> to create for the ports
      tree. If set to &#x201C;none&#x201D; then do not create a filesystem.
      Defaults to &#x201C;poudriere/ports/default&#x201D;.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" id="k">-k</code></a></dt>
  <dd>When used with <code class="Fl">-d</code>, only unregister the ports tree
      without removing the files.</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" id="m">-m</code></a>
    <var class="Ar">method</var></dt>
  <dd>When used with <code class="Fl">-c</code>, specify which
      <var class="Ar">method</var> to use to create the ports tree. Could be
      <code class="Cm">portsnap</code>, <code class="Cm">git</code>,
      <code class="Cm">null</code>,
      <code class="Cm">svn</code><span class="No">{,</span>
      <code class="Cm">+http</code> ,
      <code class="Cm">+https</code>,<code class="Cm">+file</code>,<code class="Cm">+ssh</code><span class="No">}.</span>
      The default is <code class="Cm">portsnap</code>.
    <dl class="Bl-tag">
      <dt><b class="Sy">null</b></dt>
      <dd>This option can be used to import an existing directory that already
          contains a manually managed ports tree. The path must be specified
          with <code class="Fl">-M</code> <var class="Ar">path</var>. The path
          will be null-mounted during builds.</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>When combined with <code class="Fl">-l</code>, only display the name of
      the ports tree.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar">name</var> of the ports tree to use.</dd>
  <dt><a class="permalink" href="#q"><code class="Fl" id="q">-q</code></a></dt>
  <dd>When used with <code class="Fl">-l</code>, remove the header in the list
      view.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" id="v">-v</code></a></dt>
  <dd>Show more verbose output.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm">port</code> subcommand may use the following environment
  variables:
<dl class="Bl-tag">
  <dt><b class="Sy">FETCH_BIND_ADDRESS</b></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1-devel">fetch(1)</a>.
      See <a class="Xr" href="fetch.3-devel">fetch(3)</a> for more details.</dd>
  <dt><b class="Sy">HTTP_PROXY HTTP_* http_* FTP_PROXY FTP_* http_* SSL_*
    NO_PROXY no_proxy</b></dt>
  <dd>The proxy configuration for
      <a class="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" href="fetch.3-devel">fetch(3)</a> for other supported proxy
      environment variables.</dd>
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
  <a class="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
  <a class="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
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
    <td class="foot-date">March 4, 2019</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
