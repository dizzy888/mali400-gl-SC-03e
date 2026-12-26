# mali400-gl-SC-03e

Userspace ARM Mali-400 MP4 OpenGL ES 2.0 driver (`Mali400GLDriverEX.bundle`) built on Mesa Lima for **iOS 7.1.2 (`11D257`)** running on **Samsung Galaxy S III α (SC-03E / Exynos 4412 Quad)**.

Companion repositories:
- XNU kernel & Mali-400 Lima IOKit backend: [dizzy888/xnu-SC-03e](https://github.com/dizzy888/xnu-SC-03e) (`feat/wave14-unified-preview`)
- Bootloader: [dizzy888/uniloader-SC-03e](https://github.com/dizzy888/uniloader-SC-03e) (`feat/charge-usb-suspend-fix`)

## Upstream Credits
- Derived from [`square3ang/m0xnu`](https://github.com/square3ang/m0xnu) (`gpu/ios-gl` + `mesa-lima` port) and [Mesa Lima](https://gitlab.freedesktop.org/mesa/mesa).

## Key SC-03E / iOS 7.1.2 Changes
- **Zero-copy FIMD0 direct scanout (`Fast Path A`, `selector 107`)**: `backboardd` renders linear `720x1280` BGRA8888 directly into Mali pool physical memory and flips FIMD0 via hardware VSync (`~1–4 µs` vs `~28 ms` CPU copy; 60 Hz locked).
- **iOS 7.1.2 `CARenderServer` compatibility**:
  - Flushes dirty `720x1280` scanout FBOs even when `bound_fbo != 0` on `glFlush()`.
  - Safe `(h - 1) * bpr + row_bytes` copy for `IOSurfaceWrapClientImage` borrowed buffers.
  - Row-stride alignment fallback across all processes in `wrap_TexImage2D` / `wrap_TexSubImage2D`.
  - Disables iOS 9-specific `exact_bounds_ok` (`lima_job.c`) and `check_reload_skip` (`lima_draw.c`) optimizations that caused missing 16x16 tiles in iOS 7 Notification Center blur shaders.
  - PVRTC 2bpp/4bpp software decode fallback (`pvrtc.c`).

## Repository Layout
- `ios-gl/` — `Mali400GLDriverEX` Mach-O bundle source (`gles_mesa.c`, `mali_gld.c`, `drm_mali.c`, `gl_disp_entries.h`, `gl_tramp.S`, `pvrtc.c`, `mali_abi.h`), `build-ios7.sh`, and portable `toolchain/` templates.
- `patches/mesa-lima-ios7-sc03e.patch` — Complete unified patch against upstream Mesa commit `2860cb498672a6cf5c36202039f9cc3eeed26849` (see `patches/MESA_BASE_COMMIT`).
- `bundle/Info.plist` — Bundle metadata.
- **Prebuilt binaries**: Download the verified `Mali400GLDriverEX.bundle` tarball from [GitHub Releases](https://github.com/dizzy888/mali400-gl-SC-03e/releases).

## Building from Source (Linux cross-compile)
Prerequisites: cctools (`ld64`, `ar`, `ranlib`, `strip`) in `$XNU_TOOLCHAIN` (default `~/.local/xnu-linux/bin`), `clang`, `meson`, `ninja`, and Zig's Darwin/libc++ headers (`$ZIG_LIB`).

```bash
# 1. Fetch upstream Mesa at the pinned base commit and apply the SC-03E patch
BASE=$(cat patches/MESA_BASE_COMMIT)
git init mesa-lima
git -C mesa-lima remote add origin https://gitlab.freedesktop.org/mesa/mesa.git
git -C mesa-lima fetch --depth 1 origin "$BASE"
git -C mesa-lima checkout FETCH_HEAD
git -C mesa-lima apply ../patches/mesa-lima-ios7-sc03e.patch

# 2. Materialize cross-file and libdrm.pc from templates
REPO_ROOT=$(pwd)
XNU_TOOLCHAIN=${XNU_TOOLCHAIN:-$HOME/.local/xnu-linux/bin}
MESA_SRC="$REPO_ROOT/mesa-lima"
sed -e "s|@REPO_ROOT@|$REPO_ROOT|g" -e "s|@XNU_TOOLCHAIN@|$XNU_TOOLCHAIN|g" -e "s|@MESA_SRC@|$MESA_SRC|g" \
  ios-gl/toolchain/ios7-armv7.cross.in > ios-gl/toolchain/ios7-armv7.cross
sed -e "s|@REPO_ROOT@|$REPO_ROOT|g" -e "s|@MESA_SRC@|$MESA_SRC|g" \
  ios-gl/toolchain/pkgconfig/libdrm.pc.in > ios-gl/toolchain/pkgconfig/libdrm.pc

# 3. Configure and build Mesa Lima static libraries (ensure Mach-O ranlib is first in PATH)
export PATH="$XNU_TOOLCHAIN:$PATH"
meson setup out/mesa-ios7 mesa-lima --cross-file ios-gl/toolchain/ios7-armv7.cross \
  -Dplatforms= -Dglx=disabled -Degl=disabled -Dgbm=disabled -Dgles1=enabled -Dgles2=enabled \
  -Dshared-glapi=enabled -Dgallium-drivers=lima -Dvulkan-drivers= -Dllvm=disabled \
  -Ddefault_library=static -Dbuildtype=release -Db_ndebug=true
ninja -C out/mesa-ios7

# Refresh Mach-O archive indices with cctools ranlib before linking
"$XNU_TOOLCHAIN/ranlib" out/mesa-ios7/src/gallium/drivers/lima/liblima.a \
  out/mesa-ios7/src/mesa/glapi/shared-glapi/libglapi.a

# 4. Link Mali400GLDriverEX.bundle
bash ios-gl/build-ios7.sh
```

## Installing on iOS 7.1.2 `ROOTFS.HFS`
Copy `out/ios-gl/Mali400GLDriverEX.bundle/` into:
```
/System/Library/Extensions/Mali400GLDriverEX.bundle/
```
and boot `xnu-SC-03e` with `sc03elima=1` (via `uniloader-SC-03e` `build-sc03e.py --lima`).
