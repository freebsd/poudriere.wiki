### This page is auto-generated from src/bin/poudriere-jail.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-JAIL(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-JAIL(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-jail</code> &#x2014;
<div class="Nd" title="Nd">manage jails used to build ports</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">jail</code>
      <var class="Ar" title="Ar">subcommand</var>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command manages the <code class="Nm" title="Nm">poudriere-jail</code> jails
  which are used as different building environments.
<div class="Pp"></div>
One <var class="Ar" title="Ar">subcommand</var> must be supplied.
<h1 class="Sh" title="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a></dt>
  <dd>Creates a jail. See <a class="Sx" title="Sx" href="#CAVEATS">CAVEATS</a>
      for restrictions on the names of jails.</dd>
  <dt><a class="permalink" href="#d"><code class="Fl" title="Fl" id="d">-d</code></a></dt>
  <dd>Deletes a jail.
    <div class="Pp"></div>
    If the stdin is a TTY then the command is going to ask for confirmation,
      which defaults to &#x201C;<code class="Li">N</code>&#x201D; (for
      &#x201C;no&#x201D;). Othwerwise, the specified jail is deleted without
      confirmation.</dd>
  <dt><a class="permalink" href="#i"><code class="Fl" title="Fl" id="i">-i</code></a></dt>
  <dd>Show information about a jail. See also
      <a class="Xr" title="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>.</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" title="Fl" id="l">-l</code></a></dt>
  <dd>List all poudriere jails.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a></dt>
  <dd>When combined with <code class="Fl" title="Fl">-l</code>, only display
      jail name.</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" title="Fl" id="s">-s</code></a></dt>
  <dd>Starts a jail.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" title="Fl" id="k">-k</code></a></dt>
  <dd>Kills a jail (stops it).</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" title="Fl" id="r">-r</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Rename a jail to <var class="Ar" title="Ar">name</var>.</dd>
  <dt><a class="permalink" href="#u"><code class="Fl" title="Fl" id="u">-u</code></a></dt>
  <dd>Update a jail.</dd>
</dl>
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
Except for <code class="Fl" title="Fl">-l</code>, all of the subcommands require
  the <code class="Fl" title="Fl">-j</code> option (see below).
<dl class="Bl-tag">
  <dt><a class="permalink" href="#b"><code class="Fl" title="Fl" id="b">-b</code></a></dt>
  <dd>Build the source provided with the -m src=PATH option.</dd>
  <dt><a class="permalink" href="#J"><code class="Fl" title="Fl" id="J">-J</code></a>
    <var class="Ar" title="Ar">number</var></dt>
  <dd>The <var class="Ar" title="Ar">number</var> of make jobs will run in
      parallel for buildworld. Defaults to the number of CPUs reported by:
      sysctl hw.ncpu.</dd>
  <dt><a class="permalink" href="#q"><code class="Fl" title="Fl" id="q">-q</code></a></dt>
  <dd>Remove the header when <code class="Fl" title="Fl">-l</code> is the
      specified mandatory option. Otherwise, it has no effect.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar" title="Ar">name</var> of the jail.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" title="Fl" id="v">-v</code></a>
    <var class="Ar" title="Ar">version</var></dt>
  <dd>Specifies which <var class="Ar" title="Ar">version</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. If you are using
      method ftp then the <var class="Ar" title="Ar">version</var> should in the
      form of: 9.0-RELEASE. If you are using method of svn then the
      <var class="Ar" title="Ar">version</var> should be in the form of git or
      svn branches: stable/9 or head for CURRENT. Other methods only use the
      value for display.</dd>
  <dt><a class="permalink" href="#a"><code class="Fl" title="Fl" id="a">-a</code></a>
    <var class="Ar" title="Ar">architecture</var></dt>
  <dd>Specifies which <var class="Ar" title="Ar">architecture</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. (Default: same as
      host)</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" title="Fl" id="m">-m</code></a>
    <var class="Ar" title="Ar">method</var></dt>
  <dd>Specifies which <var class="Ar" title="Ar">method</var> to use to create
      the jail. (default: <b class="Sy" title="Sy">http</b>)
    <div class="Pp"></div>
    Pre-built distribution options:
    <dl class="Bl-tag">
      <dt><b class="Sy" title="Sy">allbsd</b></dt>
      <dd>Use
          <a class="Lk" title="Lk" href="http://www.allbsd.org.">http://www.allbsd.org.</a></dd>
      <dt><b class="Sy" title="Sy">ftp</b>
        <b class="Sy" title="Sy">http</b></dt>
      <dd>Fetch from configured <b class="Sy" title="Sy">FREEBSD_HOST</b>
          variable from <span class="Pa" title="Pa">poudriere.conf</span>.</dd>
      <dt><b class="Sy" title="Sy">ftp-archive</b></dt>
      <dd>Fetch from
          <a class="Lk" title="Lk" href="http://ftp-archive.freebsd.org.">http://ftp-archive.freebsd.org.</a></dd>
      <dt><b class="Sy" title="Sy">null</b></dt>
      <dd>This option can be used to import an existing directory that already
          contains an installed system. The path must be specified with
          <code class="Fl" title="Fl">-M</code>
          <var class="Ar" title="Ar">path</var>. It is expected that this
          directory be installed to with the following:
        <div class="Pp"></div>
        <div class="Bd Bd-indent">
        <pre class="Li">
/usr/src# make installworld DESTDIR=PATH DB_FROM_SRC=1 
/usr/src# make distrib-dirs DESTDIR=PATH DB_FROM_SRC=1 
/usr/src# make distribution DESTDIR=PATH DB_FROM_SRC=1
        </pre>
        </div>
        <div class="Pp"></div>
        It will not be copied at the time of running
          <code class="Nm" title="Nm">jail</code>. Deleting the jail will
          attempt to revert any files changed by poudriere.</dd>
      <dt><b class="Sy" title="Sy">src=PATH</b></dt>
      <dd>Install from the given src directory at
          <b class="Sy" title="Sy">PATH</b>. This directory will not be built
          from. It is expected that it is already built and maps to a
          corresponding <span class="Pa" title="Pa">/usr/obj</span>
        directory.</dd>
      <dt><b class="Sy" title="Sy">tar=PATH</b></dt>
      <dd>Install from the tarball at the given
          <b class="Sy" title="Sy">PATH</b>. Note that this method requires the
          tarball contains the <span class="Pa" title="Pa">/usr/src</span> files
          as well if you plan to build any port containing modules.</dd>
      <dt><b class="Sy" title="Sy">url=PATH</b></dt>
      <dd>Fetch from given <b class="Sy" title="Sy">PATH</b>. Any URL supported
          by <a class="Xr" title="Xr" href="fetch.1-devel">fetch(1)</a> can be
          used. For example:
        <div class="Bd
          Bd-indent"><code class="Li">url=file:///mirror/10.0</code></div>
      </dd>
    </dl>
    <div class="Pp"></div>
    Build from source options:
    <dl class="Bl-tag">
      <dt><b class="Sy" title="Sy">git</b> <b class="Sy" title="Sy">git+http</b>
        <b class="Sy" title="Sy">git+https</b>
        <b class="Sy" title="Sy">git+ssh</b></dt>
      <dd>Will use git, the -v flag to set the branch name and the
          <b class="Sy" title="Sy">GIT_BASEURL</b> variable in
          <span class="Pa" title="Pa">poudriere.conf</span>.</dd>
      <dt><b class="Sy" title="Sy">src=PATH</b></dt>
      <dd>With the <code class="Fl" title="Fl">-b</code> flag, the src tree will
          be copied into the jail and built.</dd>
      <dt><b class="Sy" title="Sy">svn</b> <b class="Sy" title="Sy">svn+file</b>
        <b class="Sy" title="Sy">svn+http</b>
        <b class="Sy" title="Sy">svn+https</b></dt>
      <dd>Will use SVN and the <b class="Sy" title="Sy">SVN_HOST</b> variable in
          <span class="Pa" title="Pa">poudriere.conf</span>.</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">filesystem</var></dt>
  <dd>Specifies the <var class="Ar" title="Ar">filesystem</var> name
      (${ZPOOL}/jails/filesystem).</dd>
  <dt><a class="permalink" href="#K"><code class="Fl" title="Fl" id="K">-K</code></a>
    <var class="Ar" title="Ar">kernelname</var></dt>
  <dd>Install the jail with a kernel. If the
      <var class="Ar" title="Ar">kernelname</var> is an empty string GENERIC
      will be used. If installing from ftp then the default kernel will be
      installed what ever the <var class="Ar" title="Ar">kernelname</var> value
      is.</dd>
  <dt><a class="permalink" href="#M"><code class="Fl" title="Fl" id="M">-M</code></a>
    <var class="Ar" title="Ar">mountpoint</var></dt>
  <dd>Gives an alternative <var class="Ar" title="Ar">mountpoint</var> when
      creating jail.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>This specifies which port tree to start/stop the jail with.</dd>
  <dt><a class="permalink" href="#P"><code class="Fl" title="Fl" id="P">-P</code></a>
    <var class="Ar" title="Ar">patch</var></dt>
  <dd>Apply the specified <var class="Ar" title="Ar">patch</var> to the source
      tree before building the jail.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" title="Fl" id="S">-S</code></a>
    <var class="Ar" title="Ar">srcpath</var></dt>
  <dd>Use the specified <var class="Ar" title="Ar">srcpath</var> as the
      <span class="Ux">FreeBSD</span> source tree mounted inside the jail or
      from the host for <code class="Fl" title="Fl">-m</code>
      <var class="Ar" title="Ar">null</var>.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" title="Fl" id="t">-t</code></a>
    <var class="Ar" title="Ar">version</var></dt>
  <dd>instead of upgrading to the latest security fix of the jail version, you
      can jump to the new specified
    <var class="Ar" title="Ar">version</var>.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" title="Fl" id="z">-z</code></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd>This specifies which SET to start/stop the jail with.</dd>
  <dt><a class="permalink" href="#x"><code class="Fl" title="Fl" id="x">-x</code></a></dt>
  <dd>Build the native-xtools target using the host's
      <span class="Pa" title="Pa">/usr/src</span> tree and copy this into the
      jail. The use of <span class="Pa" title="Pa">/usr/src</span> is due to a
      bug in the native-xtools build which does not allow it to be built from
      the jail's own source. Used exclusively for cross building a ports set,
      typically via qemu-user tools.</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" title="Fl" id="C">-C</code></a>
    <var class="Ar" title="Ar">data</var></dt>
  <dd>Clean poudriere <var class="Ar" title="Ar">data</var> folders when
      deleting a jail. Only used for <b class="Sy" title="Sy">-d</b> option.
    <div class="Pp"></div>
    <span class="Pa" title="Pa">data</span> options are the following:
    <dl class="Bl-tag">
      <dt><b class="Sy" title="Sy">all</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy" title="Sy">cache</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy" title="Sy">logs</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy" title="Sy">packages</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy" title="Sy">wkrdirs</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#D"><code class="Fl" title="Fl" id="D">-D</code></a></dt>
  <dd>When creating the jail from a git checkout, clone it with the full history
      instead of a --depth=1.</dd>
</dl>
<h1 class="Sh" title="Sh" id="CAVEATS"><a class="permalink" href="#CAVEATS">CAVEATS</a></h1>
<h2 class="Ss" title="Ss" id="Jailname"><a class="permalink" href="#Jailname">Jailname</a></h2>
<code class="Fl" title="Fl">-j</code>, <code class="Fl" title="Fl">-z</code> and
  <code class="Fl" title="Fl">-p</code> are all used in the name of the jail.
<div class="Pp"></div>
Be careful to respect the names supported by jail(8):
<div class="Pp"></div>
<div class="Bd">
<pre class="Li">
    &quot;This is an arbitrary string that identifies a jail (except it 
     may not contain a '.')&quot;
</pre>
</div>
<h1 class="Sh" title="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm" title="Nm">jail</code> subcommand may use the following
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
  <dt><b class="Sy" title="Sy">MAKEOBJDIRPREFIX</b></dt>
  <dd style="width: auto;">&#x00A0;</dd>
</dl>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="jail.8-devel">jail(8)</a>,
  <a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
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
    <td class="foot-date">March 4, 2019</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
