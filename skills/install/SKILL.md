---
name: install
description: Install git-zhi and create companion symlinks — downloads the correct binary for the current platform from GitHub releases
---

<!-- ABOUTME: This skill installs the git-zhi binary and its companion symlinks. -->
<!-- ABOUTME: It downloads the correct binary for the platform and verifies the installation. -->

# crochet:install

This skill installs git-zhi if git-zhi is not already on `$PATH`. It downloads
the correct binary for the current platform from GitHub releases. It also
creates companion symlinks.

## Trigger

The user says "install git-zhi" or "set up git-zhi". This skill also applies when
a crochet skill fails because git-zhi is not found.

## Process

### Step 1: Check if git-zhi is already installed

```bash
which git-zhi
```

If git-zhi is found, report the version (`git zhi version`). Then exit.

### Step 2: Confirm installation

Tell the user:

> git-zhi is not installed. I can download the binary from GitHub and install
> it. I will put it in `~/.local/bin/`. I will create companion symlinks for
> all plugin commands.
>
> Install now?

Wait for confirmation.

### Step 3: Run the installer

```bash
curl -fsSL https://raw.githubusercontent.com/perigrin/git-zhi/pu/install.sh | sh
```

If `~/.local/bin` is not on `$PATH`, tell the user how to add it.

### Step 4: Verify

```bash
git zhi version
```

Report the success and the installed version.

## Key Constraints

- Always ask before you download and execute anything.
- Always use the binary download through `install.sh` first. It is faster, and
  it does not require a Go toolchain.
- Use `go install github.com/perigrin/git-zhi@latest` only in two cases: the
  binary download fails (network error, unsupported platform, curl not
  available), or the user explicitly asks to build from source.
- Do NOT offer `go build` as an alternative only because `go` is on `$PATH`.
- If the installation fails, show the error. Suggest a manual installation from
  https://github.com/perigrin/git-zhi/releases
