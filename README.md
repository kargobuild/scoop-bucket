# Scoop bucket for Kargo

```powershell
scoop bucket add kargobuild https://github.com/kargobuild/scoop-bucket
scoop install kargo
```

Then `scoop update kargo` as normal.

[Kargo](https://kargo.build/) is a fast, modern build and dependency management
tool for Kotlin, written in Rust.

## This repository is generated

`bucket/kargo.json` is rendered from a template in the main repository on every
release and pushed here — the version and the SHA-256 of the archive come from
that release's own `sha256sums.txt`.

**Do not edit the manifest here.** Changes belong in
[`packaging/scoop/kargo.json.tmpl`](https://github.com/kargobuild/kargo/blob/main/packaging/scoop/kargo.json.tmpl),
or they will be overwritten by the next release.

Issues and pull requests belong in
[kargobuild/kargo](https://github.comity/kargobuild/kargo/issues).
