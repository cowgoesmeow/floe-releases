# Floe — independent fork binaries

This repository distributes the CLI for a **heavily modified, independently maintained fork of [Floe](https://github.com/floeorg/floe)**, a programming language that compiles to TypeScript. It is not an official release channel of the upstream project. The fork's source repository is private; installing these binaries requires no access to it.

The fork changes the compiler and type checker, TypeScript interoperability, JavaScript and declaration output, and editor support. It also adds Bun workspace tooling, React 19 and TanStack Start starters, and build integrations. Fork versions and compatibility are independent of upstream.

## Install with mise

Supported target: **Linux x86-64 with glibc**. In `mise.toml`, add the following entry to `[tools]`:

```toml
[tools]
"github:cowgoesmeow/floe-releases" = { version = "0.3.0-privfloe.1", asset_pattern = "floe-linux-x64.tar.gz", os = ["linux/x64"] }
```

```sh
mise install
mise exec -- floe --version
```

Pin the version in your project and commit `mise.lock` if you use lockfiles. The executable is `floe`, not `floe-releases`. A server that only runs precompiled JavaScript does not need the compiler.

## Manual installation

Download `floe-linux-x64.tar.gz` and `SHA256SUMS` from the [same release](https://github.com/cowgoesmeow/floe-releases/releases). GitHub's automatic source archives contain this distribution repository, not the compiler.

```sh
sha256sum -c SHA256SUMS
tar -xzf floe-linux-x64.tar.gz
install -Dm755 floe "$HOME/.local/bin/floe"
"$HOME/.local/bin/floe" --version
```

## License and attribution

Floe was originally developed by [floeorg](https://github.com/floeorg/floe) and is distributed under the [MIT license](LICENSE). Each CLI archive includes the license and third-party notices. Retain them when redistributing the binary.
