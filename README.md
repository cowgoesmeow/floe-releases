# Floe — independent fork binaries

This repository distributes the CLI for a **heavily modified, independently maintained fork of [Floe](https://github.com/floeorg/floe)**, a programming language that compiles to TypeScript. It is not an official release channel of the upstream project. The fork's source repository is private; installing these binaries requires no access to it.

The fork changes the compiler and type checker, TypeScript interoperability, JavaScript and declaration output, and editor support. It also adds Bun workspace tooling, React 19 and TanStack Start starters, and build integrations. Fork versions and compatibility are independent of upstream.

## Install with mise

Supported targets: **Linux x64 and ARM64 (glibc)** and **Windows x64**. In the project directory, pin the CLI with [mise](https://mise.jdx.dev/):

```sh
mise use github:cowgoesmeow/floe-releases@0.4.0-privfloe.3
mise exec -- floe --version
```

Commit `mise.toml` and, if used, `mise.lock`. On another machine run `mise install`. To roll back, run `mise use` again with the previous version. The executable is `floe`, not `floe-releases`. A server that only runs precompiled JavaScript does not need the compiler.

## Manual installation

Download your archive and `SHA256SUMS` from the [same release](https://github.com/cowgoesmeow/floe-releases/releases). GitHub's automatic source archives contain this distribution repository, not the compiler.

On Linux, use `floe-linux-x64.tar.gz` or substitute `floe-linux-arm64.tar.gz` on ARM64:

```sh
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf floe-linux-x64.tar.gz
install -Dm755 floe "$HOME/.local/bin/floe"
"$HOME/.local/bin/floe" --version
```

On Windows x64, compare `Get-FileHash .\floe-windows-x64.zip -Algorithm SHA256` in PowerShell with the matching entry in `SHA256SUMS`. Extract the ZIP and add the directory containing `floe.exe` to `PATH`.

## License and attribution

Floe was originally developed by [floeorg](https://github.com/floeorg/floe) and is distributed under the [MIT license](LICENSE). Each CLI archive includes the license and third-party notices. Retain them when redistributing the binary.
