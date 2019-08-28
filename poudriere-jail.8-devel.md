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
This command manages the <code class="Nm">poudriere-jail</code> jails which are
  used as different building environments.
</section>
<section class="Sh">
<h1 class="Sh" id="SUBCOMMANDS"><a class="permalink" href="#SUBCOMMANDS">SUBCOMMANDS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a></dt>
  <dd>Create a jail. See <a class="Sx" href="#CAVEATS">CAVEATS</a> for
      restrictions on the names of jails.</dd>
  <dt><a class="permalink" href="#d"><code class="Fl" id="d">-d</code></a></dt>
  <dd>Delete a jail.
    <p class="Pp">If the stdin is a TTY then the command is going to ask for
        confirmation, which defaults to
        &#x201C;<code class="Ic">N</code>&#x201D; (for no). Othwerwise, the
        specified jail is deleted without confirmation.</p>
  </dd>
  <dt><a class="permalink" href="#i"><code class="Fl" id="i">-i</code></a></dt>
  <dd>Show information about a jail. See also
      <a class="Xr" href="poudriere-status.8-devel">poudriere-status(8)</a>.</dd>
  <dt><a class="permalink" href="#k"><code class="Fl" id="k">-k</code></a></dt>
  <dd>Kill a jail (stop it).</dd>
  <dt><a class="permalink" href="#l"><code class="Fl" id="l">-l</code></a></dt>
  <dd>List all poudriere jails.</dd>
  <dt><a class="permalink" href="#r"><code class="Fl" id="r">-r</code></a>
    <var class="Ar">name</var></dt>
  <dd>Rename a jail to <var class="Ar">name</var>.</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" id="s">-s</code></a></dt>
  <dd>Start a jail.</dd>
  <dt><a class="permalink" href="#u"><code class="Fl" id="u">-u</code></a></dt>
  <dd>Update a jail.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
Except for <code class="Fl">-l</code>, all of the subcommands require the
  <code class="Fl">-j</code> option (see below).
<dl class="Bl-tag">
  <dt><a class="permalink" href="#a"><code class="Fl" id="a">-a</code></a>
    <var class="Ar">architecture</var></dt>
  <dd>Specify the <var class="Ar">architecture</var> to use in the jail (for
      example <code class="Cm">amd64</code>). The default is the architecture of
      the host.</dd>
  <dt><a class="permalink" href="#b"><code class="Fl" id="b">-b</code></a></dt>
  <dd>Build the source provided with the <code class="Fl">-m</code>
      <code class="Cm">src=</code><var class="Ar">path</var> option.</dd>
  <dt><a class="permalink" href="#C"><code class="Fl" id="C">-C</code></a>
    <var class="Ar">data</var></dt>
  <dd>Clean poudriere <var class="Ar">data</var> folders when deleting a jail.
      Only used for <code class="Fl">-d</code> option.
    <p class="Pp">The <span class="Pa">data</span> parameter can be one of the
        following: <code class="Cm">all</code>, <code class="Cm">cache</code>,
        <code class="Cm">logs</code>, <code class="Cm">packages</code>,
        <span class="No">or</span> <code class="Cm">wkrdirs</code>.</p>
  </dd>
  <dt><a class="permalink" href="#D"><code class="Fl" id="D">-D</code></a></dt>
  <dd>Clone the Git repository with the full history when creating the jail from
      a Git checkout. The default behavior is to check out only the most recent
      commit (as if <code class="Fl">--depth=1</code> <span class="No">was
      specified to the Git command</span>).</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">filesystem</var></dt>
  <dd>Specify the <var class="Ar">filesystem</var> name
      (${<var class="Va">ZPOOL</var>}<span class="Pa">/jails/filesystem</span>).</dd>
  <dt><a class="permalink" href="#J"><code class="Fl" id="J">-J</code></a>
    <var class="Ar">maxjobs</var></dt>
  <dd>Run <var class="Ar">maxjobs</var> of
      <a class="Xr" href="make.1-devel">make(1)</a> jobs in parallel for
      buildworld. Defaults to the number of CPUs reported by:
      &#x201C;<code class="Li">sysctl hw.ncpu</code>&#x201D;.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>Specify the <var class="Ar">name</var> of the jail.</dd>
  <dt><a class="permalink" href="#K"><code class="Fl" id="K">-K</code></a>
    <var class="Ar">kernelname</var></dt>
  <dd>Install the jail with the specified kernel name. If the
      <var class="Ar">kernelname</var> is an empty string then GENERIC will be
      used. If installing from FTP then the default kernel is installed and the
      value of <var class="Ar">kernelname</var> is ignored.</dd>
  <dt><a class="permalink" href="#M"><code class="Fl" id="M">-M</code></a>
    <var class="Ar">mountpoint</var></dt>
  <dd>Use an alternative <var class="Ar">mountpoint</var> when creating the
      jail.</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" id="m">-m</code></a>
    <var class="Ar">method</var></dt>
  <dd>Specify which <var class="Ar">method</var> to use to create the jail. The
      default is <code class="Cm">http</code>.
    <p class="Pp">Pre-built distribution options:</p>
    <dl class="Bl-tag">
      <dt><a class="permalink" href="#allbsd"><code class="Cm" id="allbsd">allbsd</code></a></dt>
      <dd>Fetch from
          <a class="Lk" href="http://www.allbsd.org">http://www.allbsd.org</a>.</dd>
      <dt><a class="permalink" href="#ftp"><code class="Cm" id="ftp">ftp</code></a></dt>
      <dd>Fetch from the host specified in the
          <var class="Va">FREEBSD_HOST</var> variable in
          <span class="Pa">poudriere.conf</span>.</dd>
      <dt><a class="permalink" href="#ftp-archive"><code class="Cm" id="ftp-archive">ftp-archive</code></a></dt>
      <dd>Fetch from
          <a class="Lk" href="http://ftp-archive.freebsd.org">http://ftp-archive.freebsd.org</a>.</dd>
      <dt><a class="permalink" href="#http"><code class="Cm" id="http">http</code></a></dt>
      <dd>See <code class="Cm">ftp</code>.</dd>
      <dt><a class="permalink" href="#null"><code class="Cm" id="null">null</code></a></dt>
      <dd>This option can be used to import an existing directory that already
          contains an installed system. The path must be specified with
          <code class="Fl">-M</code> <var class="Ar">path</var>. It is expected
          that this directory be installed to with the following:
        <div class="Bd Pp Bd-indent">
        <pre>
<code class="Ic"># cd /usr/src
</code>
<code class="Ic">#
</code> <code class="Ic">make installworld DESTDIR=
</code><var class="Ar">PATH
</var> <code class="Ic">DB_FROM_SRC=1
</code>
<code class="Ic"># make distrib-dirs DESTDIR=
</code><var class="Ar">PATH
</var> <code class="Ic">DB_FROM_SRC=1
</code>
<code class="Ic"># make distribution DESTDIR=
</code><var class="Ar">PATH
</var> <code class="Ic">DB_FROM_SRC=1
</code>
        </pre>
        </div>
        <p class="Pp">It will not be copied at the time of running
            &#x201C;<code class="Li">poudriere jail</code>&#x201D;. Deleting the
            jail will attempt to revert any files changed by poudriere.</p>
      </dd>
      <dt><a class="permalink" href="#src="><code class="Cm" id="src=">src=</code></a><var class="Ar">path</var></dt>
      <dd>Install from the given directory at <var class="Ar">path</var>. This
          directory will not be built from. It is expected that it is already
          built and maps to a corresponding <span class="Pa">/usr/obj</span>
          directory.</dd>
      <dt><a class="permalink" href="#tar="><code class="Cm" id="tar=">tar=</code></a><var class="Ar">path</var></dt>
      <dd>Install from the tarball located at the given
          <var class="Ar">path</var>.
        <p class="Pp">Note that if you plan to build any port containing kernel
            modules then the specified tarball has to contain the
            <span class="Pa">/usr/src</span> files as well.</p>
      </dd>
      <dt><a class="permalink" href="#url="><code class="Cm" id="url=">url=</code></a><var class="Ar">url</var></dt>
      <dd>Fetch distribution tarballs (like <span class="Pa">base.txz</span>)
          from the given <var class="Ar">url</var>. Any URL supported by
          <a class="Xr" href="fetch.1-devel">fetch(1)</a> can be used. For
          example:
          &#x201C;<code class="Cm">url=file:///mirror/10.0</code>&#x201D;.</dd>
    </dl>
    <p class="Pp">Build from source options:</p>
    <dl class="Bl-tag">
      <dt><a class="permalink" href="#git"><code class="Cm" id="git">git</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Use Git to download the sources.
        <p class="Pp">Use the <code class="Fl">-v</code> flag to set the branch
            name. The Git server address is derived from the
            <var class="Va">GIT_BASEURL</var> variable in
            <span class="Pa">poudriere.conf</span>.</p>
        <p class="Pp">The following protocols are supported:
            <code class="Cm">git</code> <span class="No">(default)</span>,
            <code class="Cm">http</code>, <code class="Cm">https</code>,
            <span class="No">and</span> <code class="Cm">ssh</code>.</p>
      </dd>
      <dt><a class="permalink" href="#src=_2"><code class="Cm" id="src=_2">src=</code></a><var class="Ar">path</var></dt>
      <dd>Copy the source tree from <var class="Ar">path</var> into the jail,
          and build it. This option is meant to be used with the
          <code class="Fl">-b</code> flag.</dd>
      <dt><a class="permalink" href="#svn"><code class="Cm" id="svn">svn</code></a>[<code class="Cm">+</code><var class="Ar">protocol</var>]</dt>
      <dd>Will use SVN and the <code class="Ev">SVN_HOST</code> variable in
          <span class="Pa">poudriere.conf</span>. Use SVN to download the
          sources.
        <p class="Pp">The SVN host address is derived from the
            <var class="Va">SVN_HOST</var> variable in
            <span class="Pa">poudriere.conf</span>.</p>
        <p class="Pp">The following protocols are supported:
            <code class="Cm">svn</code> <span class="No">(default)</span>,
            <code class="Cm">file</code>, <code class="Cm">http</code>,
            <span class="No">and</span> <code class="Cm">https</code>.</p>
      </dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a></dt>
  <dd>When combined with <code class="Fl">-l</code>, only display jail
    name.</dd>
  <dt><a class="permalink" href="#P"><code class="Fl" id="P">-P</code></a>
    <var class="Ar">patch</var></dt>
  <dd>Apply the specified <var class="Ar">patch</var> to the source tree before
      building the jail.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">portstree</var></dt>
  <dd>Specify the ports tree to start/stop the jail with.</dd>
  <dt><a class="permalink" href="#q"><code class="Fl" id="q">-q</code></a></dt>
  <dd>Remove the header when <code class="Fl">-l</code> is the specified
      mandatory option. Otherwise, it has no effect.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" id="S">-S</code></a>
    <var class="Ar">srcpath</var></dt>
  <dd>Use the specified <var class="Ar">srcpath</var> as the
      <span class="Ux">FreeBSD</span> source tree mounted inside the jail or
      from the host for <code class="Fl">-m</code>
    <code class="Cm">null</code>.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" id="t">-t</code></a>
    <var class="Ar">version</var></dt>
  <dd>Upgrade the jail to the specified <var class="Ar">version</var> instead of
      upgrading to the latest security fix.</dd>
  <dt><a class="permalink" href="#v"><code class="Fl" id="v">-v</code></a>
    <var class="Ar">version</var></dt>
  <dd>Specify the <var class="Ar">version</var> of
      <span class="Ux">FreeBSD</span> to use in the jail. If you are using
      <code class="Fl">-m</code> <code class="Cm">ftp</code> then the
      <var class="Ar">version</var> should in the form of
      &#x201C;<code class="Cm">12.0-RELEASE</code>&#x201D;. If you are using
      <code class="Fl">-m</code> <code class="Cm">svn</code> then the
      <var class="Ar">version</var> should be in the form of Git or SVN
      branches, which is usually in the form of
      &#x201C;<code class="Cm">stable/9</code>&#x201D; or just
      &#x201C;<code class="Cm">head</code>&#x201D; for CURRENT. Other methods
      only use the <var class="Ar">version</var> value for display.</dd>
  <dt><a class="permalink" href="#x"><code class="Fl" id="x">-x</code></a></dt>
  <dd>Build the native-xtools target using the host's
      <span class="Pa">/usr/src</span> tree and copy this into the jail. The use
      of <span class="Pa">/usr/src</span> is due to a bug in the native-xtools
      build which does not allow it to be built from the jail's own source. Used
      exclusively for cross building a ports set, typically via the qemu-user
      tools.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which set to start/stop the jail with.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
The <code class="Nm">jail</code> subcommand may use the following environment
  variables:
<dl class="Bl-tag">
  <dt><a class="permalink" href="#FETCH_BIND_ADDRESS"><code class="Ev" id="FETCH_BIND_ADDRESS">FETCH_BIND_ADDRESS</code></a></dt>
  <dd>The bind address used by <a class="Xr" href="fetch.1-devel">fetch(1)</a>.
      See <a class="Xr" href="fetch.3-devel">fetch(3)</a> for more details.</dd>
  <dt><a class="permalink" href="#FTP_"><code class="Ev" id="FTP_">FTP_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>The proxy configuration for
      <a class="Xr" href="fetch.1-devel">fetch(1)</a>. See
      <a class="Xr" href="fetch.3-devel">fetch(3)</a> for other supported proxy
      environment variables.</dd>
  <dt><a class="permalink" href="#ftp_"><code class="Ev" id="ftp_">ftp_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#FTP_PROXY"><code class="Ev" id="FTP_PROXY">FTP_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#HTTP_"><code class="Ev" id="HTTP_">HTTP_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#http_"><code class="Ev" id="http_">http_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#HTTP_PROXY"><code class="Ev" id="HTTP_PROXY">HTTP_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#NO_PROXY"><code class="Ev" id="NO_PROXY">NO_PROXY</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#no_proxy"><code class="Ev" id="no_proxy">no_proxy</code></a></dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#SSL_"><code class="Ev" id="SSL_">SSL_</code></a>&#x27E8;<var class="Ar">*</var>&#x27E9;</dt>
  <dd>See
    <code class="Ev">FTP_</code>&#x27E8;<var class="Ar">*</var>&#x27E9;.</dd>
  <dt><a class="permalink" href="#MAKEOBJDIRPREFIX"><code class="Ev" id="MAKEOBJDIRPREFIX">MAKEOBJDIRPREFIX</code></a></dt>
  <dd>Related to the <code class="Fl">-x</code> flag. See
      <a class="Xr" href="build.7-devel">build(7)</a> and the implementation of
      the <code class="Nm">jail</code> subcommand for more details.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<dl class="Bl-tag">
  <dt><b class="Sy">Example 1:</b> <span class="No">Creating New
    Jail</span></dt>
  <dd>
    <p class="Pp">The following example creates a new amd64 jail called
        &#x201C;120amd64&#x201D;, that is based on <span class="Ux">FreeBSD
        12.0-RELEASE</span>.</p>
    <div class="Bd Pp Bd-indent">
    <pre>
<code class="Li">#
</code> <code class="Ic">poudriere jail -c -j 120amd64 -v 12.0-RELEASE -a amd64
</code>
    </pre>
    </div>
  </dd>
  <dt><b class="Sy">Example 2:</b> <span class="No">Checking If a Jail Already
    Exists</span></dt>
  <dd>
    <p class="Pp">The following command returns success if a poudriere jail
        called &#x201C;112i386&#x201D; already exists.</p>
    <div class="Bd Pp Bd-indent">
    <pre>
<code class="Li">#
</code> <code class="Ic">poudriere jail -l -n -q
</code> | <code class="Ic">grep --quiet '^112i386$'
</code>
    </pre>
    </div>
  </dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" href="jail.8-devel">jail(8)</a>,
  <a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" href="poudriere-image.8-devel">poudriere-image(8)</a>,
  <a class="Xr" href="poudriere-logclean.8-devel">poudriere-logclean(8)</a>,
  <a class="Xr" href="poudriere-options.8-devel">poudriere-options(8)</a>,
  <a class="Xr" href="poudriere-pkgclean.8-devel">poudriere-pkgclean(8)</a>,
  <a class="Xr" href="poudriere-ports.8-devel">poudriere-ports(8)</a>,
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
<section class="Sh">
<h1 class="Sh" id="CAVEATS"><a class="permalink" href="#CAVEATS">CAVEATS</a></h1>
<section class="Ss">
<h2 class="Ss" id="Jail_Names"><a class="permalink" href="#Jail_Names">Jail
  Names</a></h2>
The values set with the <code class="Fl">-j</code>, <code class="Fl">-z</code>,
  and <code class="Fl">-p</code> flags are all used directly in the name of the
  jail created by poudriere.
<p class="Pp">Be careful to respect the names supported by jail(8):</p>
<div class="Bd Pp Bd-indent">
<pre>
This is an arbitrary string that identifies a jail (except it
may not contain a '.').
</pre>
</div>
</section>
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">March 8, 2019</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
