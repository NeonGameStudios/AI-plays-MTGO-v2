# Supplier audit handoff

Audit date: 2026-11-18. Codex Security scan: `c105ea01-35fc-4d4c-9f9b-295160197de8` (completed). The original generated report, manifest, canonical findings, SARIF export, threat model, and supporting supplier evidence are retained in this directory. `SHA256SUMS` records the copied files.

## Scope and conclusion

This was an offline supplier and artifact review covering the pinned Winetricks 20260125 script and 13 reachable payloads, MetalSharp-Wine v7.0 source and signed ARM64 release, Daybreak MTGO 3.4.160.4716 manifests and 1,034 payload files, and four .NET ClickOnce repair files. It was not a scan of this repository's current source tree or a live installation. Supplier installers, Wine, and MTGO were not executed.

The review reported three unresolved source findings: one high severity Winetricks checksum-mismatch path in unattended mode, one medium severity conditional Winetricks self-update path, and one medium severity MetalSharp build-input provenance issue. At the time of the audit, the 13 Winetricks payloads matched their pinned hashes; the MetalSharp release ZIP matched its reviewed digest and Apple publisher checks; and the ClickOnce files matched their signed manifest sizes and digests. Those checks did not clear the source findings or establish absence of all malware.

Completed ClamAV scans reported zero detections for 5,582 Wine files, the 1,048-file Winetricks/client batch, and the two outer .NET installers. A separate whole-file hash comparison across 6,634 staged files found no matches among 542,032 known whole-file signatures. These checks have the limits recorded below and do not prove a clean bill of health.

## Open deployment items

- The installer still invokes Winetricks with `-q`; pinning the Winetricks script and its own SHA-256 does not fix Winetricks' internal fail-open behavior when a downstream payload hash mismatches. This finding remains applicable to the current installer.
- An existing Winetricks auto-update preference may still enable replacement from mutable upstream content; the scan's condition and remediation are documented in `report.md` and `findings.json`.
- MetalSharp's reviewed v7.0 ZIP is pinned and signed, but its source build accepts unchecked dependency archives. This is an upstream build-provenance risk for future releases.
- The signed Daybreak deployment manifest still advertises an HTTP update provider. The launch URL in `install.sh` and `tools/debug-session.sh` now starts over HTTPS, but that does not rewrite the publisher-signed update-provider field.
- Advisory review was a version sample, not a complete SBOM or exploitability assessment. Live ClickOnce behavior, online revocation, full source-to-binary reproduction, and the full set of Winetricks verbs were outside scope.

## Correction to the generated report

Keep `report.md` as the original scan output. Its statement that the completed Wine and .NET checks disabled ClamAV certificate shortcuts is too broad. The preserved `clam-wine-parallel.log` records a normal `clamdscan` run (`/wine: OK`, 5,582 files, zero detections) without evidence that `--nocerts` was applied. The preserved strict `--nocerts` scan completed for the two outer .NET installer EXEs (`clam-dotnet-outer.log`); strict passes for `MTGO.exe`, `Card.dll`, `WotC.MtGO.Client.Model.Home.dll`, and the four repair binaries reached time limits. `clam-bounded.log` and `clickonce-binaries.md` record those limits. Do not characterize the whole Wine bundle or client as having completed a strict no-certificate-bypass scan.

The report and inventories are point-in-time records from 2026-11-18. Re-run the relevant checks against the exact release artifacts and target environment before relying on them for a commercial release decision.
