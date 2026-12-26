# Channel manifest format

A channel is `main` (each green build of Syntagma's `main` branch) or
`release` (each release). Its manifest is `<channel>.toml`, and
`<channel>.toml.sig` is an SSH signature of that file's exact bytes:

```bash
ssh-keygen -Y sign -f <key> -n stenopos-toolchain < main.toml > main.toml.sig
```

## Fields

```toml
channel = "main"                     # the file's name
counter = 412                        # raised at every signing
expires = "2027-01-01T06:00:00Z"     # UTC; at most 7 days ahead
version = "1.0.0-rc.9+main.20261225.2fa57c6"
commit  = "2fa57c621f2f118faba3e86538cf40615ece716b"   # Syntagma
std     = "5952155f0f3539c53df6b8c6e33894aff5ac2aef"   # std
date    = "2026-12-25"
url     = "https://github.com/Stenopos/Syntagma/releases/download/main-builds/"

[bundle.x86_64]                      # `uname -m`
file   = "syntagma-1.0.0-rc.9-main.20261225.2fa57c6-linux-x86_64.tar.gz"
sha256 = "…"                         # 64 hex digits

[[history]]                          # earlier builds still published, newest first
version = "1.0.0-rc.9+main.20261224.5d64535"
commit  = "…"
std     = "…"
date    = "2026-12-24"
url     = "https://github.com/Stenopos/Syntagma/releases/download/main-builds/"

[history.bundle.x86_64]
file   = "syntagma-1.0.0-rc.9-main.20261224.5d64535-linux-x86_64.tar.gz"
sha256 = "…"
```

- `channel` must match the file's name.
- `counter` is a positive integer.
- `expires` is a UTC time.
- `version` is a toolchain version: `X` for a release, or
  `X+main.<yyyymmdd>.<commit>` for a build of `main`.
- `commit` and `std` are full commit hashes.
- `date` is a date.
- `url` is an `https://` (or `file:///`) directory URL, ending in `/`.
- Each `[bundle.<arch>]` has `file`, a plain file name (no `/`, not hidden),
  and `sha256`, the bundle's SHA-256.
- Each `[[history]]` entry is an earlier build whose bundles are still
  published (the last 9 of `main`, every release), with the same fields
  (`version`, `commit`, `std`, `date`, `url`, `[history.bundle.<arch>]`).
  `tagma toolchain install main@<version or commit>` installs one.

## What tagma accepts

tagma first fetches and checks the registry index, as `tagma dependency
fetch` does. It then accepts a manifest only when all of these hold:

1. The signature verifies, namespace `stenopos-toolchain`, under a key in
   the registry's `keys/` that has role `publisher`, the namespace
   `stenopos`, and is not revoked.
2. Every field above is present and well formed.
3. `expires` has not passed.
4. `counter` is at least the highest this machine has accepted for the
   channel (kept in the toolchains directory as `<channel>.counter`).

After that, a build older than the channel's installed one is refused, and
the bundle must match its `sha256` before anything is unpacked.

## Who writes what

- **Syntagma's CI** writes and signs `main.toml` after each green `main`
  build, and `release.toml` after each release
  (`scripts/publish-channel.sh`). It sets `counter` one above the file's
  current value, and moves the build the file named before into
  `[[history]]`.
- **This repository's CI** re-signs both files every day (the Drone cron
  job `resign`): a higher `counter`, `expires` 7 days ahead, nothing else
  changed. It checks every push with `tagma toolchain verify`, and publishes
  `main` to GitHub, where tagma reads the manifests.
