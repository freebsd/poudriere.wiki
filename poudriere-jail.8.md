### This page is auto-generated from src/bin/poudriere-jail.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-JAIL(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-JAIL(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm">poudriere-jail</code> &#x2014;
<div class="Nd">manage jails used to build ports</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td>[<var class="Ar">poudriere-options</var>] <code class="Cm">jail</code>
      <var class="Ar">subcommand</var> [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
This command manages the <code class="Nm">poudriere-jail</code> jails which are
  used as different building environments.
<p class="Pp">One <var class="Ar">subcommand</var> must be supplied.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a></dt>
  <dd>Creates a jail. See <a class="Sx" href="#CAVEATS">CAVEATS</a> for
      restrictions on the names of jails.</dd>
  <dt><a class="permalink" href="#d"><code class="Fl" id="d">-d</code></a></dt>
  <dd>Deletes a jail.
    <p class="Pp">If the stdin is a TTY then the command is going to ask for
        confirmation, which defaults to
        &#x201C;<code class="Li">N</code>&#x201D; (for &#x201C;no&#x201D;).
        Othwerwise, the specified jail is deleted without confirmation.</p>
  </dd>
  <dt><a class="permalink" href="#i"><code class="Fl" id="i">-i</code></a></dt>
  <dd>Show information about a jail. See also
      <a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>.</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" id="l">-l</code></a></dt>
  <dd>List all poudriere jails.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>When combined with <code class="Fl">-l</code>, only display jail
    name.</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" id="s">-s</code></a></dt>
  <dd>Starts a jail.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" id="k">-k</code></a></dt>
  <dd>Kills a jail (stops it).</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" id="r">-r</code></a>
    <var class="Ar">name</var></dt>
  <dd>Rename a jail to <var class="Ar">name</var>.</dd>
  <dt><a class="permalink" href="#u"><code class="Fl" id="u">-u</code></a></dt>
  <dd>Update a jail.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
Except for <code class="Fl">-l</code>, all of the subcommands require the
  <code class="Fl">-j</code> option (see below).
<dl class="Bl-tag">
  <dt><a class="permalink" href="#b"><code class="Fl" id="b">-b</code></a></dt>
  <dd>Build the source provided with the -m src=PATH option.</dd>
  <dt><a class="permalink" href="#J"><code class="Fl" id="J">-J</code></a>
    <var class="Ar">number</var></dt>
  <dd>The <var class="Ar">number</var> of make jobs will run in parallel for
      buildworld. Defaults to the number of CPUs reported by: sysctl
    hw.ncpu.</dd>
  <dt><a class="permalink" href="#q"><code class="Fl" id="q">-q</code></a></dt>
  <dd>Remove the header when <code class="Fl">-l</code> is the specified
      mandatory option. Otherwise, it has no effect.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specifies the <var class="Ar">name</var> of the jail.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" id="v">-v</code></a>
    <var class="Ar">version</var></dt>
  <dd>Specifies which <var class="Ar">version</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. If you are using
      method ftp then the <var class="Ar">version</var> should in the form of:
      9.0-RELEASE. If you are using method of svn then the
      <var class="Ar">version</var> should be in the form of git or svn
      branches: stable/9 or head for CURRENT. Other methods only use the value
      for display.</dd>
  <dt><a class="permalink" href="#a"><code class="Fl" id="a">-a</code></a>
    <var class="Ar">architecture</var></dt>
  <dd>Specifies which <var class="Ar">architecture</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. (Default: same as
      host)</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" id="m">-m</code></a>
    <var class="Ar">method</var></dt>
  <dd>Specifies which <var class="Ar">method</var> to use to create the jail.
      (default: <b class="Sy">http</b>)
    <p class="Pp">Pre-built distribution options:</p>
    <dl class="Bl-tag">
      <dt><b class="Sy">allbsd</b></dt>
      <dd>Use
          <a class="Lk" href="http://www.allbsd.org.">http://www.allbsd.org.</a></dd>
      <dt><b class="Sy">ftp</b> <b class="Sy">http</b></dt>
      <dd>Fetch from configured <b class="Sy">FREEBSD_HOST</b> variable from
          <span class="Pa">poudriere.conf</span>.</dd>
      <dt><b class="Sy">ftp-archive</b></dt>
      <dd>Fetch from
          <a class="Lk" href="http://ftp-archive.freebsd.org.">http://ftp-archive.freebsd.org.</a></dd>
      <dt><b class="Sy">null</b></dt>
      <dd>This option can be used to import an existing directory that already
          contains an installed system. The path must be specified with
          <code class="Fl">-M</code> <var class="Ar">path</var>. It is expected
          that this directory be installed to with the following:
        <div class="Bd Pp Bd-indent">
        <pre>
/usr/src# make installworld DESTDIR=PATH DB_FROM_SRC=1
/usr/src# make distrib-dirs DESTDIR=PATH DB_FROM_SRC=1
/usr/src# make distribution DESTDIR=PATH DB_FROM_SRC=1
        </pre>
        </div>
        <p class="Pp">It will not be copied at the time of running
            <code class="Nm">jail</code>. Deleting the jail will attempt to
            revert any files changed by poudriere.</p>
      </dd>
      <dt><b class="Sy">src=PATH</b></dt>
      <dd>Install from the given src directory at <b class="Sy">PATH</b>. This
          directory will not be built from. It is expected that it is already
          built and maps to a corresponding <span class="Pa">/usr/obj</span>
          directory.</dd>
      <dt><b class="Sy">tar=PATH</b></dt>
      <dd>Install from the tarball at the given <b class="Sy">PATH</b>. Note
          that this method requires the tarball contains the
          <span class="Pa">/usr/src</span> files as well if you plan to build
          any port containing modules.</dd>
      <dt><b class="Sy">url=PATH</b></dt>
      <dd>Fetch from given <b class="Sy">PATH</b>. Any URL supported by
          <a class="Xr" href="fetch.1">fetch(1)</a> can be used. For example:
        <div class="Bd
          Bd-indent"><code class="Li">url=file:///mirror/10.0</code></div>
      </dd>
    </dl>
    <p class="Pp">Build from source options:</p>
    <dl class="Bl-tag">
      <dt><b class="Sy">git</b> <b class="Sy">git+http</b>
        <b class="Sy">git+https</b> <b class="Sy">git+ssh</b></dt>
      <dd>Will use git, the -v flag to set the branch name and the
          <b class="Sy">GIT_BASEURL</b> variable in
          <span class="Pa">poudriere.conf</span>.</dd>
      <dt><b class="Sy">src=PATH</b></dt>
      <dd>With the <code class="Fl">-b</code> flag, the src tree will be copied
          into the jail and built.</dd>
      <dt><b class="Sy">svn</b> <b class="Sy">svn+file</b>
        <b class="Sy">svn+http</b> <b class="Sy">svn+https</b></dt>
      <dd>Will use SVN and the <b class="Sy">SVN_HOST</b> variable in
          <span class="Pa">poudriere.conf</span>.</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">filesystem</var></dt>
  <dd>Specifies the <var class="Ar">filesystem</var> name
      (${ZPOOL}/jails/filesystem).</dd>
  <dt><a class="permalink" href="#K"><code class="Fl" id="K">-K</code></a>
    <var class="Ar">kernelname</var></dt>
  <dd>Install the jail with a kernel. If the <var class="Ar">kernelname</var> is
      an empty string GENERIC will be used. If installing from ftp then the
      default kernel will be installed what ever the
      <var class="Ar">kernelname</var> value is.</dd>
  <dt><a class="permalink" href="#M"><code class="Fl" id="M">-M</code></a>
    <var class="Ar">mountpoint</var></dt>
  <dd>Gives an alternative <var class="Ar">mountpoint</var> when creating
    jail.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">name</var></dt>
  <dd>This specifies which port tree to start/stop the jail with.</dd>
  <dt><a class="permalink" href="#P"><code class="Fl" id="P">-P</code></a>
    <var class="Ar">patch</var></dt>
  <dd>Apply the specified <var class="Ar">patch</var> to the source tree before
      building the jail.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" id="S">-S</code></a>
    <var class="Ar">srcpath</var></dt>
  <dd>Use the specified <var class="Ar">srcpath</var> as the
      <span class="Ux">FreeBSD</span> source tree mounted inside the jail or
      from the host for <code class="Fl">-m</code>
    <var class="Ar">null</var>.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" id="t">-t</code></a>
    <var class="Ar">version</var></dt>
  <dd>instead of upgrading to the latest security fix of the jail version, you
      can jump to the new specified <var class="Ar">version</var>.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to start/stop the jail with.</dd>
  <dt><a class="permalink" href="#x"><code class="Fl" id="x">-x</code></a></dt>
  <dd>Build the native-xtools target using the host's
      <span class="Pa">/usr/src</span> tree and copy this into the jail. The use
      of <span class="Pa">/usr/src</span> is due to a bug in the native-xtools
      build which does not allow it to be built from the jail's own source. Used
      exclusively for cross building a ports set, typically via qemu-user
    tools.</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" id="C">-C</code></a>
    <var class="Ar">data</var></dt>
  <dd>Clean poudriere <var class="Ar">data</var> folders when deleting a jail.
      Only used for <b class="Sy">-d</b> option.
    <p class="Pp"><span class="Pa">data</span> options are the following:</p>
    <dl class="Bl-tag">
      <dt><b class="Sy">all</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy">cache</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy">logs</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy">packages</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
      <dt><b class="Sy">wkrdirs</b></dt>
      <dd style="width: auto;">&#x00A0;</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#D"><code class="Fl" id="D">-D</code></a></dt>
  <dd>When creating the jail from a git checkout, clone it with the full history
      instead of a --depth=1.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="CAVEATS"><a class="permalink" href="#CAVEATS">CAVEATS</a></h1>
<section class="Ss">
<h2 class="Ss" id="Jailname"><a class="permalink" href="#Jailname">Jailname</a></h2>
<code class="Fl">-j</code>, <code class="Fl">-z</code> and
  <code class="Fl">-p</code> are all used in the name of the jail.
<p class="Pp">Be careful to respect the names supported by jail(8):</p>
<div class="Bd Pp">
<pre>
    &quot;This is an arbitrary string that identifies a jail (except it
     may not contain a '.')&quot;
</pre>
</div>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm">jail</code> subcommand may use the following environment
  variables:
<dl class="Bl-tag">
  <dt><b class="Sy">FETCH_BIND_ADDRESS</b></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for more details.</dd>
  <dt><b class="Sy">HTTP_PROXY HTTP_* http_* FTP_PROXY FTP_* http_* SSL_*
    NO_PROXY no_proxy</b></dt>
  <dd>The proxy configuration for <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for other supported proxy
      environment variables.</dd>
  <dt><b class="Sy">MAKEOBJDIRPREFIX</b></dt>
  <dd style="width: auto;">&#x00A0;</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" href="jail.8">jail(8)</a>,
  <a class="Xr" href="poudriere.8">poudriere(8)</a>,
  <a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>,
  <a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>,
  <a class="Xr" href="poudriere-image.8">poudriere-image(8)</a>,
  <a class="Xr" href="poudriere-logclean.8">poudriere-logclean(8)</a>,
  <a class="Xr" href="poudriere-options.8">poudriere-options(8)</a>,
  <a class="Xr" href="poudriere-pkgclean.8">poudriere-pkgclean(8)</a>,
  <a class="Xr" href="poudriere-ports.8">poudriere-ports(8)</a>,
  <a class="Xr" href="poudriere-queue.8">poudriere-queue(8)</a>,
  <a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>,
  <a class="Xr" href="poudriere-testport.8">poudriere-testport(8)</a>,
  <a class="Xr" href="poudriere-version.8">poudriere-version(8)</a>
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
