### This page is auto-generated from src/bin/poudriere-image.8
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
<p class="Pp"><code class="Nm">poudriere-image</code> &#x2014;
    <span class="Nd">build OS filesystem images</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">poudriere</code></td>
    <td>[<var class="Ar">poudriere-options</var>] <code class="Cm">image</code>
      [<var class="Ar">options</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">Builds a filesystem image per the specified options.</p>
<p class="Pp">WARNING: This feature is still considered ALPHA.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="c"><a class="permalink" href="#c"><code class="Fl">-c</code></a>
    <var class="Ar">overlaydir</var></dt>
  <dd>This specifies an extra directory whose contents will be copied directly
      into the final image, starting from the root.</dd>
  <dt id="f"><a class="permalink" href="#f"><code class="Fl">-f</code></a>
    <var class="Ar">packagelist</var></dt>
  <dd>This specifies a list of packages to be pre-installed in the final
    image.</dd>
  <dt id="h"><a class="permalink" href="#h"><code class="Fl">-h</code></a>
    <var class="Ar">hostname</var></dt>
  <dd>This specifies the hostname used for the image. Defaults to
      <var class="Ar">poudriere-image</var>.</dd>
  <dt id="j"><a class="permalink" href="#j"><code class="Fl">-j</code></a>
    <var class="Ar">name</var></dt>
  <dd>This argument specifies the name of the jail that is used.</dd>
  <dt id="m"><a class="permalink" href="#m"><code class="Fl">-m</code></a>
    <var class="Ar">overlaydir</var></dt>
  <dd>Build a miniroot image as well (for tar type images), and copy this
      directory into the miniroot image.</dd>
  <dt id="n"><a class="permalink" href="#n"><code class="Fl">-n</code></a>
    <var class="Ar">name</var></dt>
  <dd>This specifies the name of the resulting image.</dd>
  <dt id="o"><a class="permalink" href="#o"><code class="Fl">-o</code></a>
    <var class="Ar">outputdir</var></dt>
  <dd>This argument specifies directory where the resulting image will be
      created.</dd>
  <dt id="p"><a class="permalink" href="#p"><code class="Fl">-p</code></a>
    <var class="Ar">tree</var></dt>
  <dd>This argument specifies the name of the ports tree that is used.</dd>
  <dt id="s"><a class="permalink" href="#s"><code class="Fl">-s</code></a>
    <var class="Ar">size</var></dt>
  <dd>This specifies the maximum size of the image that is built.</dd>
  <dt id="t"><a class="permalink" href="#t"><code class="Fl">-t</code></a>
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
    </dl>
  </dd>
  <dt id="X"><a class="permalink" href="#X"><code class="Fl">-X</code></a>
    <var class="Ar">excludefile</var></dt>
  <dd>This specifies a list of files to exclude from the final image.</dd>
  <dt id="z"><a class="permalink" href="#z"><code class="Fl">-z</code></a>
    <var class="Ar">set</var></dt>
  <dd>This specifies which SET to use for the build.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="poudriere.8">poudriere(8)</a>,
    <a class="Xr" href="poudriere-bulk.8">poudriere-bulk(8)</a>,
    <a class="Xr" href="poudriere-distclean.8">poudriere-distclean(8)</a>,
    <a class="Xr" href="poudriere-jail.8">poudriere-jail(8)</a>,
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
</div>
<table class="foot">
  <tr>
    <td class="foot-date">March 8, 2018</td>
    <td class="foot-os">FreeBSD 14.0-CURRENT</td>
  </tr>
</table>
