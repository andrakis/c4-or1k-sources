# c4-or1k-sources

These are the complete sources of the GPL- and LGPL-licensed software in the
OpenRISC 1000 Linux guest that [c4pc](https://github.com/andrakis/c4) ships
on its disc, under `/boot/or1k`. The hypervisor's `linux-openrisc1000`
machines boot that guest. The sources are kept as files in this repository's
[Releases](https://github.com/andrakis/c4-or1k-sources/releases), one
release for each c4pc version whose guest changes.

The disc's own notice, `/boot/or1k/NOTICE` (c4's `src/c4pc/or1k-NOTICE.txt`),
says what is in the guest and what licence each part is under.

## Release `c4pc-18e2ed59`

This release matches c4pc commit
[`18e2ed59`](https://github.com/andrakis/c4/tree/18e2ed598e2a4a3934cb6e0380317466bb2da01c)
(branch `c4pc`) and the ISO built from it. It also matches any later c4pc
whose `src/c4pc/or1k` is unchanged. The guest's root files come from
[andrakis/c4-or1k-sysroot](https://github.com/andrakis/c4-or1k-sysroot)
`c0e2d2eb`, a copy of Sebastian Macke's jor1k-sysroot.

The guest's kernel, `vmlinux.gz`, decompresses to `vmlinux.bin` with sha256
`5ffa32f944b1da6252f1e7dc91d9a100a48dc844d21fe021fbf4eed84f221065`. The
build is reproducible: building it from the files below gives the same bytes.

| Asset | What it is |
|---|---|
| `linux-5.8.tar.xz` | Mainline Linux 5.8, kernel.org's tarball. Its sha256 is in kernel.org's signed `sha256sums.asc` (in `verification.tar.gz`). |
| `linux-5.8-c4or1k.config` | The kernel's `.config`, as the build makes it. |
| `c4-or1k-recipes-18e2ed59.tar.gz` | c4's build files at `18e2ed59`. `src/c4pc/or1k/kernel` holds jor1k's 2020 kernel recipe, unchanged: `CONFIG_LINUX`, `or1ksim.dts`, `opencores-kbd.c` and four patches, plus `build.sh`. `src/c4pc/or1k/gcc` builds gcc and binutils. `src/c4pc/or1k/userland` builds DirectFB, links, DirectFB-examples and coremark, with its patches. The archive also has the `Makefile`, the `NOTICE` and `src/c4or1k/tools/mkbootfs.js`, which packs the root filesystem. |
| `or1k-toolchain.tar.bz2` | jor1k's own 2020 build recipe ([jor1k.com](https://jor1k.com/or1k-toolchain.tar.bz2)): its `Makefile`, the `progs.make` recipes the userland was built with, and their patches. |
| `or1k-gcc-b1a601a26d.tar.gz` | gcc 4.9.1, from [openrisc/or1k-gcc](https://github.com/openrisc/or1k-gcc) commit `b1a601a26d93493aa48adf087f589d1cc069ec37` (branch musl-4.9.1). This is GitHub's archive of that commit. |
| `binutils-gdb-d2db64e9.tar.gz` | binutils 2.24.51.20140817, from [openrisc/binutils-gdb](https://github.com/openrisc/binutils-gdb) commit `d2db64e9143227f9b945405ccafc40e33fc5d667`. This is GitHub's archive of that commit. |
| `gmp-6.0.0a.tar.bz2`, `mpfr-3.1.2.tar.bz2`, `mpc-1.0.2.tar.gz` (and their `.sig`) | The GMP, MPFR and MPC releases built into gcc's `cc1` (ftp.gnu.org). |
| `zlib-1.2.8.tar.gz` | zlib 1.2.8 (zlib.net), which the gcc and userland builds compile against. |
| `or1k-userland-sources.tar` | The upstream release of every program and library in the guest's userland: busybox, bash, perl, python, ruby, git, vim, X.Org, SDL, mplayer, musl and the others, 111 tarballs in `userland/`. Each is the version the guest has, checked against a distribution or upstream record where one exists (see `PROVENANCE.md`). It also holds DirectFB 1.7.7 (`directfb_1.7.7.orig.tar.gz`) and coremark 1.01, which the guest has in place of DirectFB 1.7.6 and coremark 1.0, whose sources no longer exist. |
| `verification.tar.gz` | `inputs.sha256` (every input file, in the layout the build expects); `PROVENANCE.md` (where each file came from and what vouched for it); `userland-checks.tsv`; the public keys in `keys/` and the signatures in `sigs/` that were checked; kernel.org's `sha256sums.asc`. |
| `SHA256SUMS` | The sha256 of every asset in this release. |

Two things are not in the release, because they are not sources.
- The prebuilt or1k-linux-musl gcc 4.9.1 toolchain the kernel and gcc builds
  run on. It is
  [andrakis/openrisc-toolchain](https://github.com/andrakis/openrisc-toolchain/releases/tag/x86_64-4.9.1)'s
  `or1k-gcc-musl-4.9.1.tbz` (its sha256 is in `inputs.sha256` in
  `verification.tar.gz`). It was built from the same gcc and binutils commits
  as above.
- Any binary of the guest itself.

## Rebuilding

The build runs on an x86-64 Linux host with c4's usual tools (gcc, make,
node). The archives go in one folder, `or1k-dl`, next to a checkout of c4:

```sh
git clone -b c4pc https://github.com/andrakis/c4 c4-pc
git -C c4-pc checkout 18e2ed59
git clone https://github.com/andrakis/c4-or1k-sysroot
git -C c4-or1k-sysroot checkout c0e2d2eb

mkdir or1k-dl && cd or1k-dl
# download every asset of this release here, then:
sha256sum -c SHA256SUMS
tar -xf verification.tar.gz          # inputs.sha256, keys/, sigs/, PROVENANCE.md, ...
tar -xf or1k-userland-sources.tar    # userland/
curl -LO https://github.com/andrakis/openrisc-toolchain/releases/download/x86_64-4.9.1/or1k-gcc-musl-4.9.1.tbz
sha256sum -c inputs.sha256
cd ../c4-pc
make or1k-set OR1K_DL=../or1k-dl
```

`make or1k-set` makes `.c4pc/or1kset/boot/or1k`, the disc's `/boot/or1k`.
It runs three builds, each cached in `or1k-dl/build/`:
- `make or1k-kernel`: the kernel (`src/c4pc/or1k/kernel/build.sh`; about
  1.7 GB of scratch).
- `make or1k-gcc`: gcc, binutils and their libraries for the guests, about
  25 minutes. It builds a cross gcc from the same commit first, then the
  guests' gcc with the shipped one's own configure line
  (`src/c4pc/or1k/gcc/README.md`).
- `make or1k-user`: DirectFB 1.7.7, links 2.8, DirectFB-examples 1.6.0 and
  coremark 1.01, with that cross gcc and jor1k's recipes
  (`src/c4pc/or1k/userland/README.md`).

Every other program in the guest is jor1k-sysroot's build of the upstream
release in `or1k-userland-sources.tar`, unmodified. Jor1k's `progs.make`
in `or1k-toolchain.tar.bz2` is the recipe each was built with.

Each build script also runs on its own. `build.sh` with no arguments prints
how to use it.

## Licences

Each tarball keeps its project's licence: the GNU GPL or LGPL for most of
them (Linux: GPL version 2; gcc and binutils: GPL version 3 or later, with the
GCC Runtime Library Exception for gcc's libraries; GMP, MPFR and MPC: LGPL
version 3 or later). c4's build files are under c4's licence, the GNU GPL
version 2. jor1k's recipe has no licence statement of its own; it is
published by its author at jor1k.com.
