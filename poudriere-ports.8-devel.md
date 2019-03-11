### This page is auto-generated from src/bin/poudriere-ports.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-PORTS(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-PORTS(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-ports</code> &#x2014;
<div class="Nd" title="Nd">manage ports trees</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">ports</code>
      <var class="Ar" title="Ar">subcommand</var>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command provides management of different ports trees which will be used by
  <code class="Nm" title="Nm">poudriere</code>.
<div class="Pp"></div>
One subcommand must be supplied.
<h1 class="Sh" title="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a></dt>
  <dd>Creates a ports tree.</dd>
  <dt><a class="permalink" href="#d"><code class="Fl" title="Fl" id="d">-d</code></a></dt>
  <dd>Deletes a ports tree.</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" title="Fl" id="l">-l</code></a></dt>
  <dd>List all available ports trees.</dd>
  <dt><a class="permalink" href="#u"><code class="Fl" title="Fl" id="u">-u</code></a></dt>
  <dd>Update a ports tree.</dd>
</dl>
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
Except for <code class="Fl" title="Fl">-l</code>, all of the subcommands require
  the <code class="Fl" title="Fl">-p</code> switch (see below).
<dl class="Bl-tag">
  <dt><a class="permalink" href="#B"><code class="Fl" title="Fl" id="B">-B</code></a>
    <var class="Ar" title="Ar">branch</var></dt>
  <dd>Specifies which <var class="Ar" title="Ar">branch</var> to checkout when
      using the <code class="Cm" title="Cm">svn</code> or
      <code class="Cm" title="Cm">git</code> methods. (Default:
      &#x201C;head/master&#x201D;)</dd>
  <dt><a class="permalink" href="#F"><code class="Fl" title="Fl" id="F">-F</code></a></dt>
  <dd>When used with <code class="Fl" title="Fl">-c</code>, only create the
      needed file systems (for ZFS) and directories, but do not populate
    them.</dd>
  <dt><a class="permalink" href="#M"><code class="Fl" title="Fl" id="M">-M</code></a>
    <var class="Ar" title="Ar">mountpoint</var></dt>
  <dd>Path to the source of a ports tree.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">filesystem</var></dt>
  <dd>The name of the <var class="Ar" title="Ar">filesystem</var> to create for
      the ports tree. If set to &#x201C;none&#x201D; then do not create a
      filesystem. Defaults to &#x201C;poudriere/ports/default&#x201D;.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" title="Fl" id="k">-k</code></a></dt>
  <dd>When used with <code class="Fl" title="Fl">-d</code>, only unregister the
      ports tree without removing the files.</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" title="Fl" id="m">-m</code></a>
    <var class="Ar" title="Ar">method</var></dt>
  <dd>When used with <code class="Fl" title="Fl">-c</code>, specify which
      <var class="Ar" title="Ar">method</var> to use to create the ports tree.
      Could be <code class="Cm" title="Cm">portsnap</code>,
      <code class="Cm" title="Cm">git</code>,
      <code class="Cm" title="Cm">null</code>,
      <code class="Cm" title="Cm">svn</code>
      <span class="No">{,</span><code class="Cm" title="Cm">+http</code>,<code class="Cm" title="Cm">+https</code>,<code class="Cm" title="Cm">+file</code>,<code class="Cm" title="Cm">+ssh</code><span class="No">}.</span>
      The default is <code class="Cm" title="Cm">portsnap</code>.
    <dl class="Bl-tag">
      <dt><b class="Sy" title="Sy">null</b></dt>
      <dd>This option can be used to import an existing directory that already
          contains a manually managed ports tree. The path must be specified
          with <code class="Fl" title="Fl">-M</code>
          <var class="Ar" title="Ar">path</var>. The path will be null-mounted
          during builds.</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a></dt>
  <dd>When combined with <code class="Fl" title="Fl">-l</code>, only display the
      name of the ports tree.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar" title="Ar">name</var> of the ports tree to
      use.</dd>
  <dt><a class="permalink" href="#q"><code class="Fl" title="Fl" id="q">-q</code></a></dt>
  <dd>When used with <code class="Fl" title="Fl">-l</code>, remove the header in
      the list view.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" title="Fl" id="v">-v</code></a></dt>
  <dd>Show more verbose output.</dd>
</dl>
<h1 class="Sh" title="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm" title="Nm">port</code> subcommand may use the following
  environment variables:
<dl class="Bl-tag">
  <dt><b class="Sy" title="Sy">FETCH_BIND_ADDRESS</b></dt>
  <dd>The bind address used by
      <a class="Xr" title="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" title="Xr" href="fetch.3-devel">fetch(3)</a> for more
      details.</dd>
  <dt><b class="Sy" title="Sy">HTTP_PROXY HTTP_* http_* FTP_PROXY FTP_* http_*
    SSL_* NO_PROXY no_proxy</b></dt>
  <dd>The proxy configuration for
      <a class="Xr" title="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" title="Xr" href="fetch.3-devel">fetch(3)</a> for other
      supported proxy environment variables.</dd>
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
    <td class="foot-date">March 4, 2019</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
