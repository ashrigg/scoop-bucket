# Scoop bucket for Ashrigg and Ashrigg Inspect

To install on Windows with [Scoop](https://scoop.sh), add the bucket once:

```powershell
scoop bucket add ashrigg https://github.com/ashrigg/scoop-bucket
```

[Ashrigg](https://ashrigg.com/ashrigg) builds container images from a
project's lockfiles, and runs them with no daemon. Running containers uses
WSL 2.

```powershell
scoop install ashrigg/ashrigg
```

[Ashrigg Inspect](https://ashrigg.com/inspect) writes SBOMs (SPDX and
CycloneDX) and finds known vulnerabilities in container images and
projects.

```powershell
scoop install ashrigg/ashrigg-inspect
```

They also install the short names `ashr` and `ashi`. To update later, run
`scoop update`, then `scoop update ashrigg` or
`scoop update ashrigg-inspect`.

If Scoop says that Ashrigg is still running, remove the containers that
publish ports, wait a minute, and try again.
