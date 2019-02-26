### This page is auto-generated from src/bin/poudriere-image.8
<table class="head">
  <tr>
    <td class="head-ltitle">POUDRIERE-IMAGE(8)</td>
    <td class="head-vol">FreeBSD System Manager's Manual</td>
    <td class="head-rtitle">POUDRIERE-IMAGE(8)</td>
  </tr>
</table>
<div class="manual-text">
<h1 class="Sh" title="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<code class="Nm" title="Nm">poudriere-image</code> &#x2014;
<div class="Nd" title="Nd">build OS filesystem images</div>
<h1 class="Sh" title="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm" title="Nm">poudriere</code></td>
    <td>[<div class="Op"><var class="Ar" title="Ar">poudriere-options</var></div>]
      <code class="Cm" title="Cm">image</code>
      [<div class="Op"><var class="Ar" title="Ar">options</var></div>]</td>
  </tr>
</table>
<h1 class="Sh" title="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
Builds a filesystem image per the specified options.
<div class="Pp"></div>
WARNING: This feature is still considered ALPHA.
<h1 class="Sh" title="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt><a class="permalink" href="#c"><code class="Fl" title="Fl" id="c">-c</code></a>
    <var class="Ar" title="Ar">overlaydir</var></dt>
  <dd>This specifies an extra directory whose contents will be copied directly
      into the final image, starting from the root.</dd>
  <dt><a class="permalink" href="#f"><code class="Fl" title="Fl" id="f">-f</code></a>
    <var class="Ar" title="Ar">packagelist</var></dt>
  <dd>This specifies a list of packages to be pre-installed in the final
    image.</dd>
  <dt><a class="permalink" href="#h"><code class="Fl" title="Fl" id="h">-h</code></a>
    <var class="Ar" title="Ar">hostname</var></dt>
  <dd>This specifies the hostname used for the image. Defaults to
      <var class="Ar" title="Ar">poudriere-image</var>.</dd>
  <dt><a class="permalink" href="#j"><code class="Fl" title="Fl" id="j">-j</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>This argument specifies the name of the jail that is used.</dd>
  <dt><a class="permalink" href="#m"><code class="Fl" title="Fl" id="m">-m</code></a>
    <var class="Ar" title="Ar">overlaydir</var></dt>
  <dd>Build a miniroot image as well (for tar type images), and copy this
      directory into the miniroot image.</dd>
  <dt><a class="permalink" href="#n"><code class="Fl" title="Fl" id="n">-n</code></a>
    <var class="Ar" title="Ar">name</var></dt>
  <dd>This specifies the name of the resulting image.</dd>
  <dt><a class="permalink" href="#o"><code class="Fl" title="Fl" id="o">-o</code></a>
    <var class="Ar" title="Ar">outputdir</var></dt>
  <dd>This argument specifies directory where the resulting image will be
      created.</dd>
  <dt><a class="permalink" href="#p"><code class="Fl" title="Fl" id="p">-p</code></a>
    <var class="Ar" title="Ar">tree</var></dt>
  <dd>This argument specifies the name of the ports tree that is used.</dd>
  <dt><a class="permalink" href="#s"><code class="Fl" title="Fl" id="s">-s</code></a>
    <var class="Ar" title="Ar">size</var></dt>
  <dd>This specifies the maximum size of the image that is built.</dd>
  <dt><a class="permalink" href="#t"><code class="Fl" title="Fl" id="t">-t</code></a>
    <var class="Ar" title="Ar">type</var></dt>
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
    </dl>
  </dd>
  <dt><a class="permalink" href="#X"><code class="Fl" title="Fl" id="X">-X</code></a>
    <var class="Ar" title="Ar">excludefile</var></dt>
  <dd>This specifies a list of files to exclude from the final image.</dd>
  <dt><a class="permalink" href="#z"><code class="Fl" title="Fl" id="z">-z</code></a>
    <var class="Ar" title="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build.</dd>
</dl>
<h1 class="Sh" title="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<a class="Xr" title="Xr" href="poudriere.8-devel">poudriere(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-bulk.8-devel">poudriere-bulk(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-distclean.8-devel">poudriere-distclean(8)</a>,
  <a class="Xr" title="Xr" href="poudriere-jail.8-devel">poudriere-jail(8)</a>,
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
    <td class="foot-date">March 8, 2018</td>
    <td class="foot-os">FreeBSD 13.0-CURRENT</td>
  </tr>
</table>
