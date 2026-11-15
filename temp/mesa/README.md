# P580 Midgard fixes

This override uses Mesa 26.2.6, validated on SM-P580/Mali-T830. The `9999`
package-version prefix follows the local libcamera override and keeps the
patched Mesa subpackages selected together over Alpine's Mesa packages.

The APKBUILD and its original three packaging patches come from Alpine aports
commit `82a2f41f324afea53a5225f80242404f259f72a7` (`main/mesa`). The original
aarch64 X11/Wayland, GLX, Gallium, Vulkan and subpackage configuration is retained.
`_pkgver` is the actual source version; `pkgver` is the downstream APK version.

- `0001-midgard-try-aliased-input-spill.patch`: downstream fallback between
  the aliased LD/ST and texture-input register classes on small Midgard GPUs.
  It fixes the reproduced T830 GTK linear-gradient allocation failure.
- `0002-midgard-unique-inserted-bundle-ids.patch`: upstream MR !46050,
  commit `8fde1a6795462a8456d40b6907de90fa91d7002d`, which restores missing
  spill stores in the Firefox WebRender shader. The upstream MR was not yet
  merged when imported.

Both patches were tested together in an isolated Mesa 26.2.6 build on the
P580. The user confirmed that the artifacts disappeared in Settings and other
applications. The pmaports package build itself is a separate validation step.

Sources:

- https://github.com/alpinelinux/aports/tree/82a2f41f324afea53a5225f80242404f259f72a7/main/mesa
- https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/46050

Bump `pkgrel` after changing a local patch and update the SHA512 checksums.
Retest these fixes before changing `_pkgver` or removing the override.

The override targets aarch64. Build dependencies and all aarch64 subpackages
are declared at top level because pmbootstrap does not evaluate indented
assignments in architecture case blocks. This includes the Rust, Clang,
libclc and SPIR-V build dependencies and the Rusticl/Vulkan subpackages.
