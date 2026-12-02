# Supplier artifact identity and advisory evidence

## Winetricks 20260125

Exact release commit `b76e1ee79ac57d7aceb384f74518fc423265810c` and script SHA-256 `431f82fc74000e6c864409f1d8fb495d696c03928808e3e8acffc45179312a7b`. All 11 font self-extractors and both Microsoft .NET installers matched their expected SHA-256 values. The live .NET 4.8 download did not complete. Its previously downloaded local copy independently matched the same expected SHA-256. The accompanying inventory records this source distinction.

## MetalSharp-Wine v7.0 ARM64

The downloaded ZIP matched the approved SHA-256 `68f8acce238e09da334edb36301a954996bb1b9edbe2c1c6bc60fdf483df99a0`. The identical release hash passed the Apple Developer ID requirement for Team ID `TQK8H7V7RP`, code-directory hash `1665aa2ff8f772384df1f4da5086ffb94ba62cf7`, and macOS distribution checks in the previous verification. The archive has 5,582 regular app files and 91 symlinks, excluding AppleDouble metadata. [Supplier release](https://github.com/metalsharp/MetalSharp-Wine/releases/tag/v7.0)

The exact ZIP records `Linux module host cd50dbed`. The tag gitlink is `b1ceb881dc6443da8772fbae3a906204266e21cc`. The release script writes the build checkout's HEAD into that version file immediately after building and copying the DLL. The bundled `Contents/lib/linuxhost/x86_64-windows/linuxhost.dll` has SHA-256 `9013fdbe565a89d90ba722d66be9a39adaafb8ee91b745a6b4d939e71bcad14b`. The public comparison request returned HTTP 404, leaving the mismatch unresolved. This is a build provenance discrepancy. [Version marker implementation](https://github.com/metalsharp/MetalSharp-Wine/blob/v7.0/scripts/build-linuxhost.sh#L14-L17)

The following library versions were read directly from the shipped Mach-O files and checked against their maintainers' advisories. MTGO-specific reachability and any undocumented binary backports were outside the measured evidence.

| Library in the ZIP | Published exposure |
|---|---|
| libpng 1.6.50 | Maintainer lists CVE-2025-64720 and CVE-2025-65018 among fixes in 1.6.51. [libpng 1.6.51 announcement](https://raw.githubusercontent.com/pnggroup/libpng/v1.6.51/ANNOUNCE) |
| GnuTLS 3.8.10 | Later fixes include CVE-2025-14831 and, for the DTLS path specifically, CVE-2026-33846. [GnuTLS security advisories](https://gnutls.org/security-new.html) |
| GStreamer core 1.26.7 | The maintainer lists GStreamer core releases before 1.28.8 for GST-SA-2026-0078. [GStreamer advisory](https://gstreamer.freedesktop.org/security/sa-2026-0078.html) |
| PCRE2 10.46 | The 8-bit and 16-bit builds fall in the published affected range. The application must also use the specified invalid-UTF matching option and affected operation. [PCRE2 advisory](https://github.com/PCRE2Project/pcre2/security/advisories/GHSA-9qww-pwc4-77qq) |

## Daybreak ClickOnce 3.4.160.4716

The deployment manifest SHA-256 is `4f464c455519a2c981c70b9bc45705ad5cd3253701988a1ddce907f57e86e5e9`. Its embedded SHA-256 matches the application manifest `39b6a94c73979d6a00249f76ca60d312bc64316a00dd178dc780c3f8aca3ff33`.

Both manifests passed independent exclusive XML canonicalization, the SHA-256 reference digests, the RSA-SHA256 strong-name and nested Authenticode signatures, and the binding from the publisher license to the manifest digest. The code-signing leaf was Daybreak Game Company LLC, fingerprint `3b382d7ffa028ca2d68ede29fb69210d63dd6b01fabce185ca673596777f6b2f`. Its certificate chain validated to the system-present DigiCert Trusted Root G4 at review time. This procedure did not check online revocation or Windows trust policy.

All 1,034 declared payload files were retrieved over HTTPS and matched the signed application manifest's SHA-1 values and sizes. The separate inventory records their independently calculated SHA-256 values. The signed deployment currently declares an HTTP update provider. No live ClickOnce activity or publisher trust prompts were tested. [Daybreak deployment manifest](https://mtgo.patch.daybreakgames.com/patch/mtg/live/client/MTGO.application) · [Microsoft deployment provider behavior](https://learn.microsoft.com/en-us/visualstudio/deployment/security-versioning-and-manifest-issues-in-clickonce-deployments?view=visualstudio)
