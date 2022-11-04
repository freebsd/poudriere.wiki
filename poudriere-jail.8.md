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
<p class="Pp"><code class="Nm">poudriere-jail</code> &#x2014;
    <span class="Nd">manage jails used to build ports</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-c</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-bDx</code>] [<code class="Fl">-a</code>
      <var class="Ar">architecture</var>] [<code class="Fl">-f</code>
      <var class="Ar">filesystem</var>] [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>] [<code class="Fl">-K</code>
      <var class="Ar">kernelname</var>] [<code class="Fl">-M</code>
      <var class="Ar">mountpoint</var>] [<code class="Fl">-m</code>
      <var class="Ar">method</var>] [<code class="Fl">-P</code>
      <var class="Ar">patch</var>] [<code class="Fl">-p</code>
      <var class="Ar">portstree</var>] [<code class="Fl">-S</code>
      <var class="Ar">srcpath</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-d</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-C</code> <var class="Ar">data</var>]
      [<code class="Fl">-p</code> <var class="Ar">portstree</var>]
      [<code class="Fl">-z</code> <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-i</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-z</code> <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-k</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-z</code> <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-l</code>
      [<var class="Ar">nq</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-r</code>
      <var class="Ar">name</var> <code class="Fl">-j</code>
      <var class="Ar">name</var> [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-s</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-z</code> <var class="Ar">set</var>]</td>
  </tr>
</table>
<br/>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td><code class="Cm">jail</code> <code class="Fl">-u</code>
      <code class="Fl">-j</code> <var class="Ar">name</var>
      [<code class="Fl">-x</code>] [<code class="Fl">-J</code>
      <var class="Ar">maxjobs</var>] [<code class="Fl">-t</code>
      <var class="Ar">version</var>] [<code class="Fl">-z</code>
      <var class="Ar">set</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This command manages the <code class="Nm">poudriere-jail</code>
    jails which are used as different building environments.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a></dt>
  <dd>Create a jail. See <a class="Sx" href="#CAVEATS">CAVEATS</a> for
      restrictions on the names of jails.</dd>
  <dt id="d"><a class="permalink" href="#d"><code class="Fl">-d</code></a></dt>
  <dd>Delete a jail.
    <p class="Pp">If the stdin is a TTY then the command is going to ask for
        confirmation, which defaults to
        &#x201C;<code class="Ic">N</code>&#x201D; (for no). Othwerwise, the
        specified jail is deleted without confirmation.</p>
  </dd>
  <dt id="i"><a class="permalink" href="#i"><code class="Fl">-i</code></a></dt>
  <dd>Show information about a jail. See also
      <a class="Xr" href="poudriere-status.8">poudriere-status(8)</a>.</dd>
  <dt id="k"><a class="permalink" href="#k"><code class="Fl">-k</code></a></dt>
  <dd>Kill a jail (stop it).</dd>
  <dt id="l"><a class="permalink" href="#l"><code class="Fl">-l</code></a></dt>
  <dd>List all poudriere jails.</dd>
  <dt id="r"><a class="permalink" href="#r"><code class="Fl">-r</code></a>
    <var class="Ar">name</var></dt>
  <dd>Rename a jail to <var class="Ar">name</var>.</dd>
  <dt id="s"><a class="permalink" href="#s"><code class="Fl">-s</code></a></dt>
  <dd>Start a jail.</dd>
  <dt id="u"><a class="permalink" href="#u"><code class="Fl">-u</code></a></dt>
  <dd>Update a jail.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<p class="Pp">Except for <code class="Fl">-l</code>, all of the subcommands
    require the <code class="Fl">-j</code> option (see below).</p>
<dl class="Bl-tag">
  <dt id="a"><a class="permalink" href="#a"><code class="Fl">-a</code></a>
    <var class="Ar">architecture</var></dt>
  <dd>Specify the <var class="Ar">architecture</var> to use in the jail (for
      example <code class="Cm">amd64</code>). The default is the architecture of
      the host.</dd>
  <dt id="b"><a class="permalink" href="#b"><code class="Fl">-b</code></a></dt>
  <dd>Build the source provided with the <code class="Fl">-m</code>
      <code class="Cm">src=</code><var class="Ar">path</var> option.</dd>
  <dt id="C"><a class="permalink" href="#C"><code class="Fl">-C</code></a>
    <var class="Ar">data</var></dt>
  <dd>Clean poudriere <var class="Ar">data</var> folders when deleting a jail.
      Only used for <code class="Fl">-d</code> option.
    <p class="Pp">The <span class="Pa">data</span> parameter can be one of the
        following: <code class="Cm">all</code>, <code class="Cm">cache</code>,
        <code class="Cm">logs</code>, <code class="Cm">packages</code>,
        <span class="No">or</span> <code class="Cm">wkrdirs</code>.</p>
  </dd>
  <dt id="D"><a class="permalink" href="#D"><code class="Fl">-D</code></a></dt>
  <dd>Clone the Git repository with the full history when creating the jail from
      a Git checkout. The default behavior is to check out only the most recent
      commit (as if <code class="Fl">--depth=1</code> <span class="No">was
      specified to the Git command</span>).</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
    <var class="Ar">filesystem</var></dt>
  <dd>Specify the <var class="Ar">filesystem</var> name
      (${<var class="Va">ZPOOL</var>}<span class="Pa">/jails/filesystem</span>).</dd>
  <dt id="J"><a class="permalink" href="#J"><code class="Fl">-J</code></a>
    <var class="Ar">maxjobs</var></dt>
  <dd>Run <var class="Ar">maxjobs</var> of
      <a class="Xr" href="make.1">make(1)</a> jobs in parallel for buildworld.
      Defaults to the number of CPUs reported by:
      &#x201C;<code class="Li">sysctl hw.ncpu</code>&#x201D;.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specify the <var class="Ar">name</var> of the jail.</dd>
  <dt id="K"><a class="permalink" href="#K"><code class="Fl">-K</code></a>
    <var class="Ar">kernelname</var></dt>
  <dd>Install the jail with the specified kernel name. If the
      <var class="Ar">kernelname</var> is an empty string then GENERIC will be
      used. If installing from FTP then the default kernel is installed and the
      value of <var class="Ar">kernelname</var> is ignored.</dd>
  <dt id="M"><a class="permalink" href="#M"><code class="Fl">-M</code></a>
    <var class="Ar">mountpoint</var></dt>
  <dd>Use an alternative <var class="Ar">mountpoint</var> when creating the
      jail.</dd>
  <dt id="m"><a class="permalink" href="#m"><code class="Fl">-m</code></a>
    <var class="Ar">method</var></dt>
  <dd>Specify which <var class="Ar">method</var> to use to create the jail. The
      default is <code class="Cm">http</code>.
    <p class="Pp">Pre-built distribution options:</p>
    <dl class="Bl-tag">
      <dt id="allbsd"><a class="permalink" href="#allbsd"><code class="Cm">allbsd</code></a></dt>
      <dd>Fetch from
          <a class="Lk" href="http://www.allbsd.org">http://www.allbsd.org</a>.</dd>
      <dt id="ftp"><a class="permalink" href="#ftp"><code class="Cm">ftp</code></a></dt>
      <dd>Fetch from the host specified in the
          <var class="Va">FREEBSD_HOST</var> variable in
          <span class="Pa">poudriere.conf</span>.</dd>
      <dt id="ftp-archive"><a class="permalink" href="#ftp-archive"><code class="Cm">ftp-archive</code></a></dt>
      <dd>Fetch from
          <a class="Lk" href="http://ftp-archive.freebsd.org">http://ftp-archive.freebsd.org</a>.</dd>
      <dt id="http"><a class="permalink" href="#http"><code class="Cm">http</code></a></dt>
      <dd>See <code class="Cm">ftp</code>.</dd>
      <dt id="freebsdci"><a class="permalink" href="#freebsdci"><code class="Cm">freebsdci</code></a></dt>
      <dd>Fetch from
          <a class="Lk" href="https://artifact.ci.freebsd.org">https://artifact.ci.freebsd.org</a>.</dd>
      <dt id="null"><a class="permalink" href="#null"><code class="Cm">null</code></a></dt>
      <dd>This option can be used to import an existing directory that already
          contains an installed system. The path must be specified with
          <code class="Fl">-M</code> <var class="Ar">path</var>. It is expected
          that this directory be installed to with the following:
        <div class="Bd Pp Bd-indent Li">
        <pre><code class="Ic"># cd /usr/src</code>
<code class="Ic">#</code> <code class="Ic">make installworld DESTDIR=</code><var class="Ar">PATH</var> <code class="Ic">DB_FROM_SRC=1</code>
<code class="Ic"># make distrib-dirs DESTDIR=</code><var class="Ar">PATH</var> <code class="Ic">DB_FROM_SRC=1</code>
<code class="Ic"># make distribution DESTDIR=</code><var class="Ar">PATH</var> <code class="Ic">DB_FROM_SRC=1</code></pre>
        </div>
        <p class="Pp">It will not be copied at the time of running
            &#x201C;<code class="Li">poudriere jail</code>&#x201D;. Deleting the
            jail will attempt to revert any files changed by poudriere.</p>
      </dd>
      <dt id="src="><a class="permalink" href="#src="><code class="Cm">src=</code></a><var class="Ar">path</var></dt>
      <dd>Install from the given directory at <var class="Ar">path</var>. This
          directory will not be built from. It is expected that it is already
          built and maps to a corresponding <span class="Pa">/usr/obj</span>
          directory.</dd>
      <dt id="tar="><a class="permalink" href="#tar="><code class="Cm">tar=</code></a><var class="Ar">path</var></dt>
      <dd>Install from the tarball located at the given
          <var class="Ar">path</var>.
        <p class="Pp">Note that if you plan to build any port containing kernel
            modules then the specified tarball has to contain the
            <span class="Pa">/usr/src</span> files as well.</p>
      </dd>
      <dt id="url="><a class="permalink" href="#url="><code class="Cm">url=</code></a><var class="Ar">url</var></dt>
      <dd>Fetch distribution tarballs (like <span class="Pa">base.txz</span>)
          from the given <var class="Ar">url</var>. Any URL supported by
          <a class="Xr" href="fetch.1">fetch(1)</a> can be used. For example:
          &#x201C;<code class="Cm">url=file:///mirror/10.0</code>&#x201D;.</dd>
    </dl>
    <p class="Pp">Build from source options:</p>
    <dl class="Bl-tag">
      <dt id="git"><a class="permalink" href="#git"><code class="Cm">git</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Use Git to download the sources.
        <p class="Pp">Sources will be cloned shallowly unless
            <code class="Fl">-D</code> is specified.</p>
        <p class="Pp">Output will mostly be hidden unless
            <code class="Cm">poudriere -v jail</code> is used.</p>
        <p class="Pp">Use the <code class="Fl">-v</code>
            <var class="Ar">branch</var> parameter to set the branch name when
            creating a jail.</p>
        <p class="Pp">Use the <code class="Fl">-t</code>
            <var class="Ar">branch</var> parameter to switch the branch when
            updating a jail.</p>
        <p class="Pp">The Git server address is derived from the
            <var class="Va">GIT_BASEURL</var> variable in
            <span class="Pa">poudriere.conf</span>. <code class="Fl">-U</code>
            <var class="Ar">url</var> may be used to override that value.</p>
        <p class="Pp">The following protocols are supported:
            <code class="Cm">git</code> <span class="No">(default),</span>
            <code class="Cm">+http</code>, <code class="Cm">+https</code>,
            <code class="Cm">+file</code>, <code class="Cm">+ssh</code>.</p>
      </dd>
      <dt id="src=~2"><a class="permalink" href="#src=~2"><code class="Cm">src=</code></a><var class="Ar">path</var></dt>
      <dd>Copy the source tree from <var class="Ar">path</var> into the jail,
          and build it. This option is meant to be used with the
          <code class="Fl">-b</code> flag.</dd>
      <dt id="svn"><a class="permalink" href="#svn"><code class="Cm">svn</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Use SVN to download the sources.
        <p class="Pp">Output will mostly be hidden unless
            <code class="Cm">poudriere -v jail</code> is used.</p>
        <p class="Pp">Use the <code class="Fl">-v</code>
            <var class="Ar">branch</var> parameter to set the branch name.</p>
        <p class="Pp">Use the <code class="Fl">-t</code>
            <var class="Ar">branch</var> parameter to switch the branch when
            updating a jail.</p>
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
  <dd>When combined with <code class="Fl">-l</code>, only display jail
    name.</dd>
  <dt id="P"><a class="permalink" href="#P"><code class="Fl">-P</code></a>
    <var class="Ar">patch</var></dt>
  <dd>Apply the specified <var class="Ar">patch</var> to the source tree before
      building the jail.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">portstree</var></dt>
  <dd>Specify the ports tree to start/stop the jail with.</dd>
  <dt id="q"><a class="permalink" href="#q"><code class="Fl">-q</code></a></dt>
  <dd>Remove the header when <code class="Fl">-l</code> is the specified
      mandatory option. Otherwise, it has no effect.</dd>
  <dt id="S"><a class="permalink" href="#S"><code class="Fl">-S</code></a>
    <var class="Ar">srcpath</var></dt>
  <dd>Use the specified <var class="Ar">srcpath</var> as the
      <span class="Ux">FreeBSD</span> source tree mounted inside the jail or
      from the host for <code class="Fl">-m</code>
    <code class="Cm">null</code>.</dd>
  <dt id="t"><a class="permalink" href="#t"><code class="Fl">-t</code></a>
    <var class="Ar">version</var></dt>
  <dd>Upgrade the jail to the specified <var class="Ar">version</var> instead of
      upgrading to the latest security fix.</dd>
  <dt id="U"><a class="permalink" href="#U"><code class="Fl">-U</code></a>
    <var class="Ar">url</var></dt>
  <dd>Specifies which url to checkout from when using the
      <code class="Cm">git</code> or <code class="Cm">svn</code> methods.</dd>
  <dt id="v"><a class="permalink" href="#v"><code class="Fl">-v</code></a>
    <var class="Ar">version</var></dt>
  <dd>Specify the <var class="Ar">version</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. For most methods, and
      by default if no <code class="Fl">-m</code> is specified,
      <var class="Ar">version</var> should in the form of
      &#x201C;<code class="Cm">12.0-RELEASE</code>&#x201D;. If you are using
      <code class="Fl">-m</code> <code class="Cm">git</code>, or
      <code class="Fl">-m</code> <code class="Cm">svn</code>, then the
      <var class="Ar">version</var> should be in the form of Git or SVN
      branches, which is usually in the form of
      &#x201C;<code class="Cm">stable/9</code>&#x201D; or
      &#x201C;<code class="Cm">main</code>&#x201D; for CURRENT from git. Other
      methods only use the <var class="Ar">version</var> value for display.</dd>
  <dt id="x"><a class="permalink" href="#x"><code class="Fl">-x</code></a></dt>
  <dd>Build the native-xtools target using the host's
      <span class="Pa">/usr/src</span> tree and copy this into the jail. The use
      of <span class="Pa">/usr/src</span> is due to a bug in the native-xtools
      build which does not allow it to be built from the jail's own source. Used
      exclusively for cross building a ports set, typically via the qemu-user
      tools.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which set to start/stop the jail with.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<p class="Pp">The <code class="Nm">jail</code> subcommand may use the following
    environment variables:</p>
<dl class="Bl-tag">
  <dt id="FETCH_BIND_ADDRESS"><a class="permalink" href="#FETCH_BIND_ADDRESS"><code class="Ev">FETCH_BIND_ADDRESS</code></a></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for more details.</dd>
  <dt id="FTP_"><a class="permalink" href="#FTP_"><code class="Ev">FTP_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>The proxy configuration for <a class="Xr" href="fetch.1">fetch(1)</a>. See
      <a class="Xr" href="fetch.3">fetch(3)</a> for other supported proxy
      environment variables.</dd>
  <dt id="ftp_"><a class="permalink" href="#ftp_"><code class="Ev">ftp_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="FTP_PROXY"><a class="permalink" href="#FTP_PROXY"><code class="Ev">FTP_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="HTTP_"><a class="permalink" href="#HTTP_"><code class="Ev">HTTP_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="http_"><a class="permalink" href="#http_"><code class="Ev">http_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="HTTP_PROXY"><a class="permalink" href="#HTTP_PROXY"><code class="Ev">HTTP_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="NO_PROXY"><a class="permalink" href="#NO_PROXY"><code class="Ev">NO_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="no_proxy"><a class="permalink" href="#no_proxy"><code class="Ev">no_proxy</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="SSL_"><a class="permalink" href="#SSL_"><code class="Ev">SSL_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt id="MAKEOBJDIRPREFIX"><a class="permalink" href="#MAKEOBJDIRPREFIX"><code class="Ev">MAKEOBJDIRPREFIX</code></a></dt>
  <dd>Related to the <code class="Fl">-x</code> flag. See
      <a class="Xr" href="build.7">build(7)</a> and the implementation of the
      <code class="Nm">jail</code> subcommand for more details.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<dl class="Bl-tag">
  <dt id="Example"><a class="permalink" href="#Example"><b class="Sy">Example
    1:</b></a> <span class="No">Creating New Jail</span></dt>
  <dd>
    <p class="Pp">The following example creates a new amd64 jail called
        &#x201C;120amd64&#x201D;, that is based on <span class="Ux">FreeBSD
        12.0-RELEASE</span>.</p>
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere jail -c -j 120amd64 -v 12.0-RELEASE -a amd64</code></pre>
    </div>
  </dd>
  <dt id="Example~2"><a class="permalink" href="#Example~2"><b class="Sy">Example
    2:</b></a> <span class="No">Checking If a Jail Already Exists</span></dt>
  <dd>
    <p class="Pp">The following command returns success if a poudriere jail
        called &#x201C;112i386&#x201D; already exists.</p>
    <div class="Bd Pp Bd-indent Li">
    <pre><code class="Li">#</code> <code class="Ic">poudriere jail -l -n -q</code> | <code class="Ic">grep --quiet '^112i386$'</code></pre>
    </div>
  </dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="jail.8">jail(8)</a>,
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
    <a class="Xr" href="poudriere-version.8">poudriere-version(8)</a></p>
</section>
<section class="Sh">
<h1 class="Sh" id="AUTHORS"><a class="permalink" href="#AUTHORS">AUTHORS</a></h1>
<p class="Pp"><span class="An">Baptiste Daroussin</span>
    &#x27E8;bapt@FreeBSD.org&#x27E9;
  <br/>
  <span class="An">Bryan Drewery</span> &#x27E8;bdrewery@FreeBSD.org&#x27E9;</p>
</section>
<section class="Sh">
<h1 class="Sh" id="CAVEATS"><a class="permalink" href="#CAVEATS">CAVEATS</a></h1>
<section class="Ss">
<h2 class="Ss" id="Jail_Names"><a class="permalink" href="#Jail_Names">Jail
  Names</a></h2>
<p class="Pp">The values set with the <code class="Fl">-j</code>,
    <code class="Fl">-z</code>, and <code class="Fl">-p</code> flags are all
    used directly in the name of the jail created by poudriere.</p>
<p class="Pp">Be careful to respect the names supported by jail(8):</p>
<div class="Bd Pp Bd-indent Li">
<pre>This is an arbitrary string that identifies a jail (except it
may not contain a '.').</pre>
</div>
</section>
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">August 19, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
