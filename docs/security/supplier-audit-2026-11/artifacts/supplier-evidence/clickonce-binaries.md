# Microsoft ClickOnce repair binaries

The exact .NET 4.0 package yielded `netfx_Core.mzz` (SHA-256 `2db8044459098d36a812b3c333b406de4a30fd3c8bd11d789f534741f36b5e43`). Offline extraction recovered both `dfshim.dll` architectures and both packaged `System.Deployment.dll` entries. The native shims contain the `ShOpenVerbApplication` export and version string `4.0.31106.0`. The managed entries are byte-identical and include version string `4.0.30319.1`. This describes the fallback repair files, since setup can retain an already-installed non-placeholder DLL.

| File | SHA-256 |
|---|---|
| AMD64 dfshim | `68133fe3aedf57ae83e92349a8a8bce467c75c60b28fe25419e5b4b7043bd302` |
| x86 dfshim | `f63f7b90f0fc3bdf296eef69e70561ed218e2a08c5d8e69133d5ec7197db50fa` |
| Both System.Deployment entries | `928fc6d1721938bc1503faddfee62b41564aa783c4658b9c7755f8d9cdd0fc43` |

ClamAV's normal scan validated Authenticode and skipped deeper matching for these four entries. A separate offline scan was started with `--nocerts` to disable that shortcut. The malware logs are kept separately from the publisher checks.

Daybreak's shipped x86 and x64 SQLite interop DLLs report SQLite 3.46.1 and source ID `65fff7bd60662615a46de2e521725e1a8ae92441c4142f676850a04f4bb7c484`. That release predates later fixes such as CVE-2025-6965. The applicable query paths, configuration and runtime exploitability were not established. [SQLite 3.46.1 release](https://www.sqlite.org/releaselog/3_46_1.html) · [SQLite vulnerability guidance](https://www.sqlite.org/cves.html)
