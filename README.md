# Koloq scoop bucket

The scoop manifests of [Koloq](https://koloq.org), for Windows (x64, arm64), installed
without administrator rights:

- `koloq`, the development kit: the compiler, the virtual machine, the package manager
  and the tools;
- `koloq-runtime`, Koloq Runtime: the virtual machine and `kqapp`, to install and run
  Koloq programs.

```powershell
scoop bucket add koloq https://github.com/koloq-lang/scoop-bucket
scoop install koloq
koloq skills install --user   # the skills for coding agents, optional
```

or `scoop install koloq-runtime`. The two cannot be installed together: the kit holds the
runtime's commands too.

`bucket/koloq.json` and `bucket/koloq-runtime.json` are written at each release by the
release workflow of [koloq-lang/koloq](https://github.com/koloq-lang/koloq)
(`install/scoop.sh`), from the release's signed `SHA256SUMS`: do not edit them here.
Issues go to [koloq-lang/koloq](https://github.com/koloq-lang/koloq/issues).
