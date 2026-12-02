# MTGO supplier audit threat model

The pinned Winetricks script runs with the installing macOS account's authority. Its MTGO call graph includes fonts, .NET installation, Windows version and sound settings. Mutable asset hosts, inherited environment, cached files and optional Winetricks execution modes are distinct trust boundaries.

The signed and pinned MetalSharp-Wine bundle loads native and translated code. Its packaging scripts bring in source dependencies, prebuilt redistributables and compatibility components under supplier build authority. This review looks for provenance gaps and unexpected behavior in the tag source and relevant patch stack. The original bundle and its nested files are inspected as data.

ClickOnce receives deployment and application manifests and installs publisher-selected payloads under Wine. Daybreak's HTTPS origin, manifest signatures, file hashes, and the declared update provider are separate trust controls. No exploitation or vendor code execution is within the offline source scan. Runtime validation requires an isolated Apple Silicon macOS environment with the pinned runtime.

---

## Saved Model Context

- Source: scan
- Scan: c105ea01-35fc-4d4c-9f9b-295160197de8
- Target: source
- Snapshot: codex-security-snapshot/v1:sha256:c0ace8b20d06ced91fc9bb7ff77ea1cdfe96ddd588cdc99620c6322c5c3ba2ee
- Result status: completed
- Model origin: generated
- Model scope: not recorded
- Scan scope: .
- Scan scope description: Supplier audit for commercial MTGO deployment. Covers pinned Winetricks and the MetalSharp-Wine tag source with supplemental package integrity, known-malware scanning, component advisory sampling, and Daybreak ClickOnce artifact checks.
