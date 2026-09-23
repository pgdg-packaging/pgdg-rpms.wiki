# Packaging Rust extensions (pgrx)

This page describes how PostgreSQL extensions written in Rust with the
[pgrx](https://github.com/pgcentralfoundation/pgrx) framework are packaged.
The first one is `postgresql_anonymizer` 3.x.

## Why this is different from a C extension

1. **Dependencies are downloaded by cargo.** A Rust program depends on many third
   party libraries ("crates") that `cargo build` normally downloads from
   crates.io. Our builds run without network access (mock has none), and an RPM
   build has to give the same result on every builder. So we ship the crates
   ourselves in a **vendor tarball**, and build with `cargo build --frozen`.
2. **The build tool has to match the library.** pgrx extensions are built with
   `cargo pgrx`, and the `cargo-pgrx` version must be **exactly** the version of
   the `pgrx` crate the extension uses. Every pgrx release series (0.19, 0.20, ...)
   therefore gets its own build tool package.
3. **New Rust needed.** pgrx 0.19 requires Rust 1.96 or newer, and its crates use
   Rust edition 2024. See "Supported distributions" below.

## Package layout

| Package | Directory | What it is |
|---|---|---|
| `cargo-pgrx019` | `rpm/redhat/main/common/cargo-pgrx019` | The build tool, for pgrx 0.19.x. Installs `/usr/bin/cargo-pgrx-0.19` (the name carries the series, so several series can be installed together). Not PostgreSQL specific, so it is a *common* package. |
| `postgresql_anonymizer_NN` | `rpm/redhat/main/non-common/postgresql_anonymizer` | The extension, built per PostgreSQL major version. It has `BuildRequires: cargo-pgrx019 = <version>`. |

The distribution directories (`F-45`, `AL-2023`, `SLES-16`, ...) and the
per-PostgreSQL-version symlinks (`rpm/redhat/18/postgresql_anonymizer/...`)
follow the same rules as for every other package.

When an extension moves to a new pgrx series, a new `cargo-pgrxNNN` package
(copy of the previous one with `pgrx_series` and the version changed) has to be
added first, and the extension's `BuildRequires` changed to it.

## Supported distributions

The Rust toolchain has to be at least the MSRV of pgrx (1.96 for 0.19).
Check the available version before adding a distribution:

| Distribution | Rust in the distro (Sep 2026) | Status |
|---|---|---|
| Fedora 43 / 44 / 45 | 1.98 | supported |
| Amazon Linux 2023 | up to 1.98 | supported |
| SLES 16 / openSUSE Leap 16 | 1.98 (`rust1.98`) | supported |
| RHEL / Rocky / Alma 8, 9, 10 | 1.92 at most | not supported yet. RHEL 10.3 and 9.9 (November 2026) will ship Rust 1.97, so EL10 and EL9 can be added then. |
| SLES 15 / openSUSE Leap 15.6 | 1.77 (measured on Leap 15.6) | not supported |

## The vendor tarball

The vendor tarball is an ordinary `SourceN:` file, like the upstream tarball, but
upstream does not publish it, so we create and host it ourselves. It is too big
for git (tens of MB), so it is **not committed**, like the upstream tarballs. The
spec has its full URL in `SourceN:`.

It has to be made again for every new upstream version, on a machine with network
access and a recent `cargo` (1.85 or newer, for edition 2024 crates).

For a package that has a `Cargo.lock` that is consistent with its own version:

```
tar xf cargo-pgrx-0.19.1.crate && cd cargo-pgrx-0.19.1
cargo vendor --locked vendor
tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner -cf - vendor \
    | xz -T0 -6 > ../cargo-pgrx-0.19.1-vendor.tar.xz
```

For `postgresql_anonymizer` do **not** use `--locked`. Upstream's `Cargo.lock` of
3.2.2 still lists the crate itself as `3.2.0-dev`, so `--locked` fails. The spec
fixes that one line with `sed` in `%prep`:

```
tar xf postgresql_anonymizer-3.2.2.tar.gz && cd postgresql_anonymizer-3.2.2
cargo vendor vendor
tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner -cf - vendor \
    | xz -T0 -6 > ../postgresql_anonymizer-3.2.2-vendor.tar.xz
```

Notes:

* The `tar` options fix the order, time stamps and owners, so packing the same
  vendor tree twice gives a byte-identical file.
* The archive must have a top level `vendor/` directory: `%setup -a` unpacks it
  into the source tree and the spec's `.cargo/config.toml` points to it.
* Another `cargo` version can vendor a slightly different set of files, so a new
  tarball does not have to match an old one bit for bit. It only has to build.
* Upload it, put the URL into the spec, and remember that `spectool -g` needs the
  URL to be reachable.

## Spec file conventions

Things every Rust extension spec here has to do (see `postgresql_anonymizer.spec`
for a working example):

**BuildRequires**

```
BuildRequires:	rust >= 1.96
BuildRequires:	cargo >= 1.96
BuildRequires:	cargo-pgrx019 = 0.19.1
BuildRequires:	postgresql%{pgmajorversion}-devel
BuildRequires:	clang clang-devel gcc
```

* `clang` and `clang-devel` are for bindgen, which `pgrx-pg-sys` uses to generate
  the bindings of the PostgreSQL headers.
* `rustfmt` is needed too, as the bindings are formatted with it. It is a
  separate package on Fedora and Amazon Linux (`rustfmt`), and part of the
  `rust1.NN` package on SLES, so it is required per distribution.

**%prep**: unpack the vendor tarball with `%setup -a`, fix `Cargo.lock` if needed,
and write `.cargo/config.toml`:

```
[source.crates-io]
replace-with = "vendored-sources"

[source.vendored-sources]
directory = "vendor"
```

**%build**

```
export CARGO_HOME="$PWD/.cargo-home"
export PGRX_HOME="$PWD/.pgrx-home"
# Keep the debug information for the debuginfo package:
export CARGO_PROFILE_RELEASE_DEBUG=2
export CARGO_PROFILE_RELEASE_STRIP=none
%{?build_rustflags:export RUSTFLAGS="%{build_rustflags}"}
export PATH=%{pginstdir}/bin:$PATH

# Point pgrx to the installed PostgreSQL. This writes $PGRX_HOME/config.toml
# and does not download or build a PostgreSQL:
cargo-pgrx-0.19 pgrx init --pg%{pgmajorversion}=%{pginstdir}/bin/pg_config

cargo-pgrx-0.19 pgrx package --pg-config %{pginstdir}/bin/pg_config
```

* `pgrx init` is required. Without it `pgrx package` stops with "config.toml not
  found. Have you run `cargo pgrx init` yet?".
* The two `CARGO_PROFILE_RELEASE_*` variables are needed on every distribution so
  that a debuginfo package is created and the binaries are stripped by rpm, not
  by cargo. `%build_rustflags` exists only on Fedora, hence the `%{?...}`.
* `cargo pgrx package` builds the extension and lays out a tree in
  `target/release/<crate>-pgNN/` that mirrors the paths of `pg_config`, so
  `%install` copies that tree into `%{buildroot}`.

**%install / %files**: copy the tree, then install any data files that the
upstream Makefile installs but `cargo pgrx package` does not. List the files
explicitly (do not use a broad glob), and package the upstream license file with
`%license`.

**Licenses.** The binary contains the code of all its crates, so `License:` has to
cover them. To audit, in the source tree with the vendor tarball unpacked:

```
cargo tree --offline --frozen -e normal,build --target x86_64-unknown-linux-gnu \
    --prefix none --format '{l}' | sed 's/ (\*)$//' | sort | uniq -c | sort -rn
```

This lists the licenses of the crates that are compiled into the binary (`-e
normal,build` leaves out the development dependencies). Write the combined
SPDX expression into `License:` and explain it in a comment above it.

## Testing in mock

`cargo-pgrxNNN` is not in any repository yet, so the extension cannot get it
from there. Build the tool first, put the result into a local repository, and add
it to the mock configuration:

```
# 1. build the build tool
sudo mock -r pgdg-fedora-45-pg18-x86_64 --resultdir res1 --rebuild cargo-pgrx019-*.src.rpm

# 2. make a local repo of it
mkdir localrepo && cp res1/cargo-pgrx019-*.x86_64.rpm localrepo/ && createrepo_c localrepo

# 3. mock configuration that adds the repo, e.g. anon-f45.cfg
include('/etc/mock/pgdg-fedora-45-pg18-x86_64.cfg')
config_opts['root'] = 'pgdg-anon-f45-pg18'
config_opts['dnf.conf'] += """
[localpgrx]
name=localpgrx
baseurl=file:///full/path/to/localrepo
gpgcheck=0
enabled=1
"""

# 4. build the extension
sudo mock -r ./anon-f45.cfg --resultdir res2 --rebuild postgresql_anonymizer_18-*.src.rpm
```

Make the SRPM with `rpmbuild -bs` after `spectool -g -S` (or with the `Makefile`)
in a directory that has the vendor tarball.

The build takes about 5 minutes for the extension (a fat LTO build of about 240
crates) and about 4 for `cargo-pgrx019`. No network is needed.

Building is not enough. Install the built RPM together with `postgresqlNN-server`
in the chroot (`mock --no-clean --install ...`, then `mock --chroot`), start a
PostgreSQL with the extension in `shared_preload_libraries` if it needs it, and
run `CREATE EXTENSION`, then call some of its functions.

## Checklist for a new version

1. Get the new upstream tarball and check its `Cargo.toml`/`Cargo.lock` for the
   `pgrx` version. If it is a new series, add a new `cargo-pgrxNNN` package first.
2. Check the MSRV (`rust-version`) against the Rust versions of the distributions.
3. Make the vendor tarball, upload it, update `SourceN:` and the changelog.
4. Audit the licenses and update `License:` if it changed.
5. Build both packages in mock on Fedora, Amazon Linux 2023 and SLES 16 and run
   `CREATE EXTENSION`.
6. Do not bump `Release:` on a spec that has not been built yet; amend the
   changelog entry instead.

## Known issues

* **Upgrade from 1.x.** The old `postgresql_anonymizer` 1.x was written in C. The
  3.x Rust version is a different implementation and does not upgrade in place:
  the extension has to be created again in the databases that used it.
* **Wrong crate version in `Cargo.lock`** (3.2.2): see the vendor section above.
* **`rpmlint`**: `no-soname` for the module, spelling errors for words like
  "subcommand" and "anonymization", and the OpenSSL crypto-policy warning of
  `cargo-pgrx-0.19` (which comes from upstream code) are expected.
