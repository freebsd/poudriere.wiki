### This page is auto-generated from src/man/poudriere-image.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-IMAGE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-IMAGE(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm">poudriere image</code> &#x2014;
<div class="Nd">build OS filesystem images</div>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere image</code></td>
    <td><code class="Fl">-j</code> <var class="Ar">name</var>
      <code class="Fl">-t</code> <var class="Ar">type</var>
      [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
Builds a filesystem image per the specified options.
<p class="Pp">WARNING: This feature is still considered ALPHA.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#A"><code class="Fl" id="A">-A</code></a>
    <var class="Ar">post-script</var></dt>
  <dd>Source the <var class="Ar">post-script</var> file after populating the
      <code class="Ev">$WRKDIR</code>/world directory.
    <p class="Pp">See the <a class="Sx" href="#ENVIRONMENT">ENVIRONMENT</a>
        section for a list of environment variables that are available.</p>
  </dd>
  <dt><a class="permalink" href="#b"><code class="Fl" id="b">-b</code></a></dt>
  <dd>Place the swap partition before the primary partition(s) to allow the
      primary partition to be grown to fill the remaining space on a disk.</dd>
  <dt><a class="permalink" href="#B"><code class="Fl" id="B">-B</code></a>
    <var class="Ar">pre-script</var></dt>
  <dd>Source the <var class="Ar">pre-script</var> file instead of using the
      default methods to create the image file, add partitions, format
      filesystems, and then mount them to <code class="Ev">$WRKDIR</code>/world
      before the contents are installed to that directory.
    <p class="Pp">See the <a class="Sx" href="#ENVIRONMENT">ENVIRONMENT</a>
        section for a list of environment variables that are available or may
        need to be populated by the script.</p>
  </dd>
  <dt><a class="permalink" href="#c"><code class="Fl" id="c">-c</code></a>
    <var class="Ar">overlaydir</var></dt>
  <dd>This specifies an extra directory whose contents will be copied directly
      into the final image, starting from the root.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" id="f">-f</code></a>
    <var class="Ar">packagelist</var></dt>
  <dd>This specifies a list of packages to be pre-installed in the final
    image.</dd>
  <dt><a class="permalink" href="#h"><code class="Fl" id="h">-h</code></a>
    <var class="Ar">hostname</var></dt>
  <dd>This specifies the hostname used for the image. Defaults to
      <var class="Ar">poudriere-image</var>.</dd>
  <dt><a class="permalink" href="#i"><code class="Fl" id="i">-i</code></a>
    <var class="Ar">originimage</var></dt>
  <dd>Path to a previously built full.img.gz.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" id="j">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>This argument specifies the name of the jail that is used.</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" id="m">-m</code></a>
    <var class="Ar">overlaydir</var></dt>
  <dd>Build a miniroot image as well (for tar type images), and copy this
      directory into the miniroot image.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" id="n">-n</code></a>
    <var class="Ar">name</var></dt>
  <dd>This specifies the name of the resulting image.</dd>
  <dt><a class="permalink" href="#o"><code class="Fl" id="o">-o</code></a>
    <var class="Ar">outputdir</var></dt>
  <dd>This argument specifies directory where the resulting image will be
      created.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" id="p">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>This argument specifies the name of the ports tree that is used.</dd>
  <dt><a class="permalink" href="#S"><code class="Fl" id="S">-S</code></a>
    <var class="Ar">snapshotname</var></dt>
  <dd>Name of the snapshot for zsnapshot type.</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" id="s">-s</code></a>
    <var class="Ar">size</var></dt>
  <dd>This specifies the maximum size of the image that is built.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" id="t">-t</code></a>
    <var class="Ar">type</var></dt>
  <dd>This specifies the type of image to create:
    <dl class="Bl-tag">
      <dt>iso</dt>
      <dd>An ISO 9660 format image.</dd>
      <dt>iso+mfs</dt>
      <dd>An ISO 9660 format image where the root filesystem is MFS
        mounted.</dd>
      <dt>iso+zmfs</dt>
      <dd>An ISO 9660 format image where the root filesystem is LZ77 compressed
          and is MFS mounted.</dd>
      <dt>usb</dt>
      <dd>A GPT-layout prepared UFS2 image containing a UEFI boot loader.</dd>
      <dt>usb+mfs</dt>
      <dd>A GPT-layout prepared UFS2 image containing a UEFI boot loader where
          the root filesystem is MFS mounted.</dd>
      <dt>usb+zmfs</dt>
      <dd>A GPT-layout prepared UFS2 image containing a UEFI boot loader where
          the root filesystem is LZ77 compressed and is MFS mounted.</dd>
      <dt>rawdisk</dt>
      <dd>A raw UFS2, softupdates-enabled, disk image.</dd>
      <dt>zrawdisk</dt>
      <dd>A raw ZFS disk image.</dd>
      <dt>tar</dt>
      <dd>An XZ-compressed tarball.</dd>
      <dt>firmware</dt>
      <dd>A NanoBSD style image with a GPT partitions and a UEFI boot
        loader.</dd>
      <dt>rawfirmware</dt>
      <dd>A raw disk image.</dd>
      <dt>embedded</dt>
      <dd>Create a u-boot ready embedded image.</dd>
      <dt>zsnapshot</dt>
      <dd>Create a zfs snapshot full and incremental to be used in a jail.</dd>
    </dl>
  </dd>
  <dt><a class="permalink" href="#w"><code class="Fl" id="w">-w</code></a>
    <var class="Ar">size</var></dt>
  <dd>This specifies the size of the swap partition to be added to the image.
      Size 0 skips the creation of a swap partition.</dd>
  <dt><a class="permalink" href="#X"><code class="Fl" id="X">-X</code></a>
    <var class="Ar">excludefile</var></dt>
  <dd>This specifies a list of files to exclude from the final image.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" id="z">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="ENVIRONMENT"><a class="permalink" href="#ENVIRONMENT">ENVIRONMENT</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#IMAGESIZE"><code class="Ev" id="IMAGESIZE">IMAGESIZE</code></a></dt>
  <dd>The size of the image file to be created, in bytes.</dd>
  <dt><a class="permalink" href="#IMAGENAME"><code class="Ev" id="IMAGENAME">IMAGENAME</code></a></dt>
  <dd>The name of the image (from <code class="Fl">-n</code>
      <var class="Ar">name</var>).</dd>
  <dt><a class="permalink" href="#WORLDDIR"><code class="Ev" id="WORLDDIR">WORLDDIR</code></a></dt>
  <dd>The path to the directory that is the root of the image.</dd>
  <dt><a class="permalink" href="#zroot"><code class="Ev" id="zroot">zroot</code></a></dt>
  <dd>The name of the ZFS pool. The pre-script should populated this variable
      with the name of the ZFS pool that is created, if any.</dd>
  <dt><a class="permalink" href="#md"><code class="Ev" id="md">md</code></a></dt>
  <dd>The name of the <a class="Xr" href="mdconfig.8-devel">mdconfig(8)</a>
      device corresponding to the image file. The pre-script should populated
      this variable with the name of the md device created, so that is is
      properly cleaned up after the image is created.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="CUSTOMIZATION"><a class="permalink" href="#CUSTOMIZATION">CUSTOMIZATION</a></h1>
<section class="Ss">
<h2 class="Ss" id="Create_optional_src.conf"><a class="permalink" href="#Create_optional_src.conf">Create
  optional src.conf</a></h2>
An optional src.conf which will be used for building images. Any of the
  following are allowed and will be applied in the order shown:
<p class="Pp"></p>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/&lt;jailname&gt;-src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/image-&lt;jailname&gt;-src.conf</span></code></div>
<div class="Bd
  Bd-indent"><code class="Li"><span class="Pa">/usr/local/etc/poudriere.d/image-&lt;jailname&gt;-&lt;setname&gt;-src.conf</span></code></div>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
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
</div>
<table class="foot">
  <tr>
    <td class="foot-date">August 3, 2021</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
