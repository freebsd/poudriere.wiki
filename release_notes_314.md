# Release Notes

## 3.1.4

- jail -cx: Fix incorrect hard linking.
- Support building powerpc from powerpc64 without qemu.
- Document that '.' is not allowed in -jzp
- jail_start: Enforce no '.' in -jzp.
- Run ldconfig -m (/etc/rc.d/ldconfig) on jail startup rather than
  jail creation.