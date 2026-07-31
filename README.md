# gh-setup-crane

Installs a pinned [crane](https://github.com/google/go-containerregistry) release and
**verifies the download before installing it**. Fails closed when verification isn't possible.

```yaml
- uses: sbe-devops/gh-setup-crane@v0.1.0
  with:
    version: "0.21.8"
```

Strongest form — pin the digest in *your* repo, so an upstream artifact change fails the build:

```yaml
- uses: sbe-devops/gh-setup-crane@v0.1.0
  with:
    version: "0.21.8"
    expected-sha256: 9a528bee5f3443a9b20a25b46040ed518384b07c470ad444028fdb2dcebd4056
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `version` | `0.21.8` | Release to install, no leading `v` |
| `expected-sha256` | `""` | Pin the platform archive digest; checked *instead of* upstream `checksums.txt` |

## What the verification does and does not prove

`checksums.txt` ships from the **same release** as the archive, so verifying against it proves
**integrity** — the download is intact, and an archive swapped without updating `checksums.txt`
is caught. It is **not provenance**: anyone able to replace the release asset could replace
`checksums.txt` too. Use `expected-sha256` for the stronger guarantee.

## Why this exists

crane ships no setup action, so per `standards/github-actions.md` it sits at tier 3 — an SBE
`gh-setup-<tool>` action rather than an inline `curl`.
