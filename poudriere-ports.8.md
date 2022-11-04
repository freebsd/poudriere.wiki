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
<p class="Pp"><code class="Nm">poudriere-ports</code> &#x2014;
    <span class="Nd">manage ports trees</span></p>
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
<p class="Pp">This command provides management of different ports trees which
    will be used by <code class="Nm">poudriere</code>.</p>
<p class="Pp">One subcommand must be supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a></dt>
  <dd>Creates a ports tree.</dd>
  <dt id="d"><a class="permalink" href="#d"><code class="Fl">-d</code></a></dt>
  <dd>Deletes a ports tree.</dd>
  <dt id="l"><a class="permalink" href="#l"><code class="Fl">-l</code></a></dt>
  <dd>List all available ports trees.</dd>
  <dt id="u"><a class="permalink" href="#u"><code class="Fl">-u</code></a></dt>
  <dd>Update a ports tree.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<p class="Pp">Except for <code class="Fl">-l</code>, all of the subcommands
    require the <code class="Fl">-p</code> switch (see below).</p>
<dl class="Bl-tag">
  <dt id="B"><a class="permalink" href="#B"><code class="Fl">-B</code></a>
    <var class="Ar">branch</var></dt>
  <dd>Specifies which <var class="Ar">branch</var> to checkout when using the
      <code class="Cm">git</code> or <code class="Cm">svn</code> methods.</dd>
  <dt id="F"><a class="permalink" href="#F"><code class="Fl">-F</code></a></dt>
  <dd>When used with <code class="Fl">-c</code>, only create the needed file
      systems (for ZFS) and directories, but do not populate them.</dd>
  <dt id="M"><a class="permalink" href="#M"><code class="Fl">-M</code></a>
    <var class="Ar">mountpoint</var></dt>
  <dd>Path to the source of a ports tree.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
    <var class="Ar">filesystem</var></dt>
  <dd>The name of the <var class="Ar">filesystem</var> to create for the ports
      tree. If set to &#x201C;none&#x201D; then do not create a filesystem.
      Defaults to &#x201C;poudriere/ports/default&#x201D;.</dd>
  <dt id="k"><a class="permalink" href="#k"><code class="Fl">-k</code></a></dt>
  <dd>When used with <code class="Fl">-d</code>, only unregister the ports tree
      without removing the files.</dd>
  <dt id="m"><a class="permalink" href="#m"><code class="Fl">-m</code></a>
    <var class="Ar">method</var></dt>
  <dd>Specify which <var class="Ar">method</var> to use to create the ports
      tree. The default is <code class="Cm">git+https</code>.
    <dl class="Bl-tag">
      <dt id="portsnap"><a class="permalink" href="#portsnap"><code class="Cm">portsnap</code></a></dt>
      <dd>Uses <a class="Xr" href="portsnap.8">portsnap(8)</a>
        (deprecated).</dd>
      <dt id="null"><a class="permalink" href="#null"><code class="Cm">null</code></a></dt>
      <dd>This option can be used to import an existing directory that already
          contains a manually managed ports tree. The path must be specified
          with <code class="Fl">-M</code> <var class="Ar">path</var>. The path
          will be null-mounted during builds.</dd>
      <dt id="git"><a class="permalink" href="#git"><code class="Cm">git</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Use Git to download the sources.
        <p class="Pp">Sources will be cloned shallowly unless
            <code class="Fl">-D</code> is specified.</p>
        <p class="Pp">Output will mostly be hidden unless
            <code class="Cm">poudriere -v ports</code>, or
            <code class="Fl">-v</code>, are used.</p>
        <p class="Pp">Use the <code class="Fl">-B</code>
            <var class="Ar">branch</var> parameter to set the branch name. The
            Git server address is derived from the
            <var class="Va">GIT_PORTSURL</var> variable in
            <span class="Pa">poudriere.conf</span>. <code class="Fl">-U</code>
            <var class="Ar">url</var> may be used to override that value.</p>
        <p class="Pp">The following protocols are supported:
            <code class="Cm">git</code> <span class="No">(default),</span>
            <code class="Cm">+http</code>, <code class="Cm">+https</code>,
            <code class="Cm">+file</code>, <code class="Cm">+ssh</code>.</p>
      </dd>
      <dt id="svn"><a class="permalink" href="#svn"><code class="Cm">svn</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Use SVN to download the sources.
        <p class="Pp">Output will mostly be hidden unless
            <code class="Cm">poudriere -v ports</code>, or
            <code class="Fl">-v</code>, are used.</p>
        <p class="Pp">Use the <code class="Fl">-B</code>
            <var class="Ar">branch</var> parameter to set the branch name.</p>
        <p class="Pp">The SVN host address is derived from the
            <var class="Va">SVN_HOST</var> variable in
            <span class="Pa">poudriere.conf</span>. <code class="Fl">-U</code>
            <var class="Ar">url</var> may be used to override that value.</p>
        <p class="Pp">The following protocols are supported:
            <code class="Cm">svn</code> <span class="No">(default),</span>
            <code class="Cm">+http</code>, <code class="Cm">+https</code>,
            <code class="Cm">+file</code>, <code class="Cm">+ssh</code>.</p>
      </dd>
    </dl>
  </dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a></dt>
  <dd>When combined with <code class="Fl">-l</code>, only display the name of
      the ports tree.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar">name</var> of the ports tree to use.</dd>
  <dt id="q"><a class="permalink" href="#q"><code class="Fl">-q</code></a></dt>
  <dd>When used with <code class="Fl">-l</code>, remove the header in the list
      view.</dd>
  <dt id="U"><a class="permalink" href="#U"><code class="Fl">-U</code></a>
    <var class="Ar">url</var></dt>
  <dd>Specifies which url to checkout from when using the
      <code class="Cm">git</code> or <code class="Cm">svn</code> methods.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a></dt>
  <dd>Show more verbose output.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<ul class="Bl-item">
  <li id="default">Creates a new checkout from Git called
      <a class="permalink" href="#default"><b class="Sy">default</b></a> from
      FreeBSD's official ports tree branch
      <a class="permalink" href="#main"><b class="Sy" id="main">main</b></a>.
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere ports -c</code></pre>
    </div>
  </li>
  <li id="2021Q1">Creates a new checkout from Git called
      <b class="Sy">quarterly</b> from FreeBSD's official ports tree branch
      <a class="permalink" href="#2021Q1"><b class="Sy">2021Q1</b></a>.
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere ports -c -p quarterly -B 2021Q1</code></pre>
    </div>
  </li>
  <li>Updates ports tree named <b class="Sy">quarterly</b>.
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere ports -u -p quarterly</code></pre>
    </div>
  </li>
  <li id="local">Import a local manually-managed ports tree named
      <a class="permalink" href="#local"><b class="Sy">local</b></a> from
      <span class="Pa">/usr/ports</span>.
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere ports -c -p local -m null -M /usr/ports</code></pre>
    </div>
  </li>
</ul>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<p class="Pp">The <code class="Nm">port</code> subcommand may use the following
    environment variables:</p>
<dl class="Bl-tag">
  <dt id="FETCH_BIND_ADDRESS"><a class="permalink" href="#FETCH_BIND_ADDRESS"><b class="Sy">FETCH_BIND_ADDRESS</b></a></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for more details.</dd>
  <dt id="HTTP_PROXY"><a class="permalink" href="#HTTP_PROXY"><b class="Sy">HTTP_PROXY
    HTTP_* http_* FTP_PROXY FTP_* http_* SSL_* NO_PROXY no_proxy</b></a></dt>
  <dd>The proxy configuration for <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for other supported proxy
      environment variables.</dd>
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
    <td class="foot-date">April 9, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
