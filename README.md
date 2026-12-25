# Stenopos toolchain channels

The signed manifests that `tagma toolchain install main|release`, `update`
and `check` read (design ADR-0066). Each names a build of the Syntagma
toolchain and where its bundles are. It holds no code and no binaries.

| Path | What it is |
|------|------------|
| `main.toml` + `.sig` | The newest green build of Syntagma's `main` |
| `release.toml` + `.sig` | The newest release |

Each manifest is signed by the package registry's `stenopos` publisher key
(the key Stenopos CI signs its packages with), which the registry's root
key approves. tagma takes that key from the registry index it has already
checked, so these manifests need no trust of their own. A manifest carries
a `counter` and an `expires` time: CI re-signs both manifests daily with a
higher counter and a fresh 7-day expiry, and tagma refuses a manifest that
has expired or is older than one it has already seen.

The exact format is [FORMAT.md](FORMAT.md). Check a checkout, signatures
included, with:

```bash
tagma toolchain verify .
```

## Using a copy

To install from a mirror or a copy of this repository (on a machine
without the network, say), set `toolchains = "<url or directory>"` in
`~/.config/stenopos/tagma.toml`, or `STENOPOS_TOOLCHAINS_URL`. The bundles
each manifest names must be reachable from its `url`.

## Verify a manifest by hand

```bash
# keys/stenopos-ci.pub from the registry
printf 'stenopos-ci %s\n' "$(cat stenopos-ci.pub)" > signers
ssh-keygen -Y verify -f signers -I stenopos-ci -n stenopos-toolchain \
    -s main.toml.sig < main.toml
```

## Licence

MIT or Apache-2.0, at your option.
