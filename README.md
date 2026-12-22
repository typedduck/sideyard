# sideyard

Your coding agent works in the project, not in your home directory.

> **Not released yet.** The source code, documentation and signed release archives will be published in this repository with v0.1.0. To be notified, choose **Watch → Custom → Releases**.

An AI coding agent runs commands with your rights, and so does every build script of every package you install. On an ordinary setup both can read your SSH keys, your other projects and every token in your environment. sideyard gives each project a box that sees only what the project needs: its source, a read-only copy of the agent's secret, the shared skills and the host directories the project names. The secret is never an environment variable: it never appears in `podman inspect`, or in any process's environment but the agent's.

**On macOS the box is a Linux guest of its own** under krunkit, with its own kernel, disks, network and podman. It boots in about a second. A container that escaped its guest would find another project as far away as on another machine.

**On Linux the box is a rootless container** on the host's kernel. That boundary is thinner than a guest's, and a process that escapes it runs as you, but your home directory and your other projects are not mounted into it.

![Isolation boundaries on macOS: host, guest, rootless podman, container, dev user](docs/images/01-overview-macos.svg)

## What you would otherwise build yourself

Each of these can be done by hand: a VM per project with its own podman, a user mapping so the agent can write your source, SELinux labels, a secret that stays out of the environment, language servers that talk to the editor on your host, and toolchain pins that report drift instead of updating themselves. Done by hand, each project carries its own copy, and a fix reaches one of them. sideyard does it from one descriptor per project, and the runtime flags live in the command, so a fix reaches every project at once.

## What lives in the box

A side yard is the space beside the house. The toolchain, and the agent harness you choose to work in it, live alongside the host rather than on it.

The agent harness (Claude Code or opencode), compilers, browsers and test runtimes live in images. The host keeps only Podman and one self-contained `sideyard` binary, and on macOS krunkit. Each project gets a container with exactly the tools it needs, pinned to versions that change when the project says so rather than when the package manager does.

It runs on Linux, and on macOS 15 Sequoia or later with Apple Silicon. Intel Macs are not supported.

![Image layers from fedora:45 to project image, and each flavor's privileges](docs/images/02-images-and-flavors.svg)

## What v0.1.0 brings

- **One descriptor per project** naming its image, flavor, source, volumes and ports, plus a `Containerfile` that adds the project's toolchain.
- **Two flavors** on a shared base: one for projects that start containers, one with a browser desktop for projects that drive one.
- **Services, sidecars and language servers**: a development server started with the container, a database beside it, and language servers in the box that talk to an editor on the host.
- **Shared agent skills**, defined once on the host and mounted read-only into every box.
- **A secret that is never an environment variable.** The harness's secret is mounted read-only, and only the harness reads it.
- **Signed, reproducible releases** for Linux on arm64 and amd64 and for macOS on Apple Silicon. The signing key never touches the forge.

## License

Apache License 2.0. See [LICENSE](LICENSE).
