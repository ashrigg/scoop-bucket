# Scoop bucket for Ashrigg Inspect

[Ashrigg Inspect](https://ashrigg.com/inspect) writes SBOMs (SPDX and
CycloneDX) and finds known vulnerabilities in container images and
projects. To install it on Windows with [Scoop](https://scoop.sh):

```powershell
scoop bucket add ashrigg https://github.com/ashrigg/scoop-bucket
scoop install ashrigg/ashrigg-inspect
```

This also installs the short name `ashi`. To update later, run
`scoop update ashrigg-inspect`.
