# alpine/gmp

The Alpine Linux aport that built `gmp` (`6.3.0-r4`, riscv64), whose `libgmp.so.10` is in the Lean guest image
(`/usr/lib/libgmp.so.10`, the one shared library `lean` needs besides musl): the `APKBUILD` and the patch it applies,
byte for byte as they are at the aports commit below. Every file here is listed in `../../index.json` (component
`gmp`, `files`) with its URL and sha256, taken from xvm's `guest/base/licenses/sources.lock`.

| | |
|---|---|
| aports commit | `206e7b39f7884d62a174aba4d33a42454518c1c2` (from the package's `.PKGINFO`) |
| directory | <https://gitlab.alpinelinux.org/alpine/aports/-/tree/206e7b39f7884d62a174aba4d33a42454518c1c2/main/gmp> |
| raw file URL | `https://gitlab.alpinelinux.org/alpine/aports/-/raw/206e7b39f7884d62a174aba4d33a42454518c1c2/main/gmp/<file>` |
| upstream source | `gmp-6.3.0.tar.xz` from gmplib.org = tag `v6.3.0` of `xuwaters/gmp`, the submodule `../../gmp` |
| licence of these files | the aports tree's own terms; the patch modifies LGPL-3.0-or-later OR GPL-2.0-or-later code |

xvm installs the package unchanged: `guest lean` copies `libgmp.so.10*` from it into the image's root (xvm repository,
`scripts/xvm/lib/guest-lean.mjs`; each published version's `licenses/guest/<v>/lean/recipe/`).
