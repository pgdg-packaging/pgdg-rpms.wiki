# Why packaging Rust extensions is harder than packaging C extensions

This page explains why PostgreSQL extensions written in Rust (usually built with [pgrx](https://github.com/pgcentralfoundation/pgrx)) take much more work to package as RPMs than traditional C extensions built with PGXS.

Most of the difficulty comes from one design difference. **A C extension is a thin layer on top of shared libraries that the distro already ships and maintains. A Rust extension brings its entire dependency tree with it and links all of it statically into one `.so`.** Almost every problem below follows from that.

---

## 1. Dependencies: crates vs. system libraries

### C extension

It uses `BuildRequires: openssl-devel, libxml2-devel` and so on. Those libraries are separate packages with stable sonames. When OpenSSL is patched, the distro updates one package and every consumer picks up the fix at runtime.

### Rust extension

- **A large dependency tree.** `Cargo.toml` names a few direct dependencies, but they pull in 200–500 crates in total. Their exact versions are pinned in `Cargo.lock`.
- **Crates are source code, not libraries.** They are compiled into the final binary, so there is no shared `.so` to update later.
- **Two ways to package them, both awkward:**
  - *Package each crate as its own `rust-<crate>-devel` RPM* (the Fedora approach). This is clean but a huge amount of work, and the crate versions in the distro often don't match what the extension's `Cargo.lock` asks for.
  - *Vendor everything* (`cargo vendor`) into a tarball that ships as a second `Source:`. This is what PGDG does. It works, but the vendor tarball has to be regenerated and re-hosted on every upstream release.
- **Builds run offline.** mock and koji builds have no network access, so `cargo build` can't download anything. The build needs a `.cargo/config.toml` source replacement that points at `vendor/`, and `Cargo.lock` must be present. If upstream doesn't commit `Cargo.lock`, dependency resolution isn't reproducible.
- **Patching is fiddly.** Each vendored crate has a `.cargo-checksum.json`, so patching a crate means updating or blanking its checksums.
- **The vendor tarball is bloated.** It includes crates for every platform, such as `windows-sys` and `winapi`, which can add tens of MB, unless they are filtered out with a tool like [`cargo-vendor-filterer`](https://github.com/coreos/cargo-vendor-filterer).

---

## 2. Toolchain version (MSRV)

C compilers on Enterprise Linux are effectively always new enough. Rust is not:

- Crates raise their **minimum supported Rust version** (`rust-version` in `Cargo.toml`) often. One transitive dependency bump can require a newer compiler than the distro has.
- Builds can't use `rustup` to get a newer toolchain. They are limited to the distro's `rust` / `cargo` packages, and on RHEL those only update at minor releases.
- As a result, a package can be blocked on a distro until that distro ships a new enough Rust. For example, `postgresql_anonymizer` and `cargo-pgrx` need Rust >= 1.96, so they can't be built on EL10 until RHEL 10.3 ships Rust 1.97.
- The workaround, pinning older crate versions, means maintaining a forked `Cargo.lock`.

---

## 3. pgrx-specific issues

- **The `cargo-pgrx` version must exactly match the `pgrx` crate version** in the extension's `Cargo.lock`. That's why PGDG ships versioned packages such as `cargo-pgrx019`. Different extensions may pin different pgrx versions, so these packages have to be installable side by side.
- **bindgen at build time.** pgrx generates Rust bindings from the PostgreSQL headers, so the build needs `clang` / `libclang` and `llvm` as BuildRequires. A C extension only needs `pg_config` and PGXS.
- **Per-major builds.** `cargo pgrx init` (or `--pg-config`) has to be set up for each PostgreSQL major version, and a Cargo feature flag (`pg16`, `pg17`, `pg18`, …) selects the target. Support for a new PostgreSQL major has to arrive in pgrx first, then in the extension.
- **Build cost.** Each PostgreSQL major recompiles the whole dependency graph, often with LTO. That means minutes to tens of minutes and several GB of RAM per build, compared with seconds for a typical PGXS extension.

---

## 4. Security and maintenance

- **CVE response.** When a vulnerable crate (for example `time` or `rustls`) is fixed, every package that vendored it needs a rebuild, and the packager has to know which packages did. Adding `Provides: bundled(crate(<name>)) = <version>` helps with tracking, and [`cargo audit`](https://github.com/rustsec/rustsec/tree/main/cargo-audit) can scan a `Cargo.lock` for known advisories. With a C extension, updating the system library is usually enough.
- **Licensing.** The RPM `License:` tag has to cover every crate compiled into the binary. That is often 10 or more licenses (MIT, Apache-2.0, BSD-3-Clause, Unicode-3.0, ISC, …). Tools like `cargo-license` or `%cargo_license_summary` generate the list, but it has to be checked again on every update.

---

## 5. RPM mechanics

- **Macros vary by distro.** Fedora's `cargo-rpm-macros` (`%cargo_prep -v vendor`, `%cargo_build`, `%cargo_license`) help, but their availability and version differ across EL releases, SLES and Amazon Linux. Calling `cargo` directly with explicit flags is often simpler.
- **Large binaries and debuginfo.** Static linking produces large `.so` files and very large `-debuginfo` packages. `find-debuginfo` runs slowly on them.
- **Architecture gaps.** Some crates (for example `ring`, or anything using hand-written assembly or SIMD) have uneven support on ppc64le, s390x and aarch64.
- **No `make install`.** `cargo pgrx package` produces a staging tree that has to be copied into `%{buildroot}` by hand, with the right `pkglibdir` and `sharedir` paths.

---

## Side by side

| | C extension | Rust/pgrx extension |
|---|---|---|
| **Dependencies** | Shared distro libraries, dynamically linked | Hundreds of crates, statically compiled in |
| **Sources** | One upstream tarball | Upstream tarball + a vendor tarball that the packager builds and hosts |
| **Toolchain** | Any gcc in the distro | Recent `rustc` (MSRV), plus clang/libclang for bindgen |
| **Build tool** | PGXS (`make`) | `cargo-pgrx`, exact version match required |
| **Build time / RAM** | Seconds, small | Minutes to tens of minutes, several GB |
| **CVE fix** | Update the library package | Rebuild every package that bundled the crate |
| **`License:` tag** | Usually one license | All crate licenses combined |

---

## Summary

A C extension relies on the distro to handle its dependencies. A Rust extension makes the packager handle them: a pinned dependency tree, a fast-moving compiler, and a toolchain whose version must match exactly, for every PostgreSQL major version and every distro.
