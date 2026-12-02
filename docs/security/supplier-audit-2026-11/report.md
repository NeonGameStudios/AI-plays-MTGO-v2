# Security Review: source

## Scope

Supplier audit for commercial MTGO deployment. Covers pinned Winetricks and the MetalSharp-Wine tag source with supplemental package integrity, known-malware scanning, component advisory sampling, and Daybreak ClickOnce artifact checks.

- Scan mode: repository
- Target kind: directory\_snapshot
- Target ID: target\_sha256\_f5448cfe579369fbecca3ef39e49474ae8224be50372730978a008e2213901ea
- Snapshot digest: codex-security-snapshot/v1:sha256:c0ace8b20d06ced91fc9bb7ff77ea1cdfe96ddd588cdc99620c6322c5c3ba2ee
- Included paths: .
- Excluded paths: none
- Artifacts reviewed: Pinned Winetricks 20260125 source and 13 MTGO-reachable packages, MetalSharp-Wine v7.0 tag snapshot and approved ARM64 ZIP, Daybreak MTGO 3.4.160.4716 signed manifests and 1,034 client files, Four Microsoft ClickOnce repair binaries from the .NET Framework 4.0 installer, See artifacts/supplier-evidence for full manifest payload digests, scanner logs and component advisory evidence.

Limitations and exclusions:
- Winetricks has about 550 declared verbs and supports user-defined verbs. Only the shared script paths and MTGO's four invoked verbs were traced.
- Full native and proprietary dependency source and a reproducible source-to-binary build were unavailable. The Wine/FEX review considered supplier packaging and representative ARM64 patches. Advisory sampling was not a complete SBOM assessment.
- No disposable Apple Silicon macOS runtime was available for exact MetalSharp-Wine installation and update testing. The Microsoft ClickOnce implementation remains outside full source access.
- ClamAV certificate shortcuts were disabled for the completed Wine bundle and .NET executable checks. A supplemental stricter client pass reached time limits on MTGO.exe, Card.dll, and WotC.MtGO.Client.Model.Home.dll. The normal 1,048-file Winetricks and client batch reported zero detections. Full recursive .NET unpacking was time-limited, and four ClickOnce repair entries were independently extracted and inspected.
- Excluded Unused Winetricks verbs and optional payloads: Excluded from review
- Excluded Complete upstream Wine, FEX and proprietary source review and source-to-binary reproduction: Excluded from review
- Excluded Live ClickOnce install and update under MetalSharp-Wine: Excluded from review

### Scan Summary

| Field | Value |
| --- | --- |
| Scan outcome | completed |
| Reportable findings | 3 |
| Severity mix | high: 1, medium: 2 |
| Confidence mix | high: 3 |
| Validation mode | Independent static source review, cryptographic signature and hash checks, and offline ClamAV scanning. |

Canonical artifacts: `scan-manifest.json` and `findings.json`. This report is a deterministic projection of those files.

## Threat Model

# MTGO supplier audit threat model

The pinned Winetricks script runs with the installing macOS account's authority. Its MTGO call graph includes fonts, .NET installation, Windows version and sound settings. Mutable asset hosts, inherited environment, cached files and optional Winetricks execution modes are distinct trust boundaries.

The signed and pinned MetalSharp-Wine bundle loads native and translated code. Its packaging scripts bring in source dependencies, prebuilt redistributables and compatibility components under supplier build authority. This review looks for provenance gaps and unexpected behavior in the tag source and relevant patch stack. The original bundle and its nested files are inspected as data.

ClickOnce receives deployment and application manifests and installs publisher-selected payloads under Wine. Daybreak's HTTPS origin, manifest signatures, file hashes, and the declared update provider are separate trust controls. No exploitation or vendor code execution is within the offline source scan. Runtime validation requires an isolated Apple Silicon macOS environment with the pinned runtime.

## Findings

| Finding | Severity | Confidence | Detailed write-up |
| --- | --- | --- | --- |
| [Quiet Winetricks installation accepts fresh downloads that fail SHA-256 verification](#finding-1) | high | high | inline below |
| [MetalSharp’s release build consumes dependency archives without verifying their bytes](#finding-2) | medium | high | inline below |
| [Existing Winetricks auto-update settings can replace and execute the pinned script](#finding-3) | medium | high | inline below |

### Confidence Scale

| Label | Meaning |
| --- | --- |
| high | Direct evidence supports the finding with no material unresolved blocker. |
| medium | Evidence supports a plausible issue, but material runtime or reachability proof remains. |
| low | Evidence is incomplete and the item is retained only for explicit follow-up. |

<a id="finding-1"></a>

### [1] Quiet Winetricks installation accepts fresh downloads that fail SHA-256 verification

| Field | Value |
| --- | --- |
| Severity | high |
| Confidence | high |
| Confidence rationale | Two independent reviewers and the parent traced the same CLI option, mismatch handler, continuation prompt and caller. |
| Category | Supply-chain integrity |
| CWE | CWE-354 |
| Affected lines | winetricks:5348, winetricks:1695-1697, winetricks:1241-1247, winetricks:205-208, winetricks:9587-9597 |

#### Summary

The pinned Winetricks script can still consume a substituted downstream installer. In the actual quiet CLI configuration, its SHA-256 mismatch prompt continues without input.

#### Root Cause

Fresh downloads pass through `w_verify_sha256sum`. That routine routes a mismatch to `w_askpermission`, whose unattended non-GUI path assumes yes. The calling recipe then opens a font payload or runs a .NET executable.

**Unattended option** — `winetricks:5348`

The installer passes `-q`, which sets unattended behavior through this option.

```bash
        -q|--unattended) winetricks_set_unattended 1 ;;
```

**Downloaded payload verification** — `winetricks:1695-1697`

Successful download paths pass the newly fetched file to the shared checksum verifier.

```bash
    if test "${_W_sum}" && test ! "${checksum_ok}"; then
        w_verify_shasum "${_W_sum}" "${_W_cache}/${_W_file}"
    fi
```

**SHA-256 mismatch prompts to continue** — `winetricks:1241-1247`

The integrity failure goes through the general continuation prompt instead of a mandatory error.

```bash
    w_get_sha256sum "${_W_vs_file}"
    if [ "${_W_gotsha256sum}"x != "${_W_vs_wantsum}"x ] ; then
        if [ "${WINETRICKS_FORCE}" = 1 ]; then
            w_warn "sha256sum mismatch! However --force was used, so trying anyway. Caveat emptor."
        else
            w_askpermission "SHA256 mismatch!\n\nURL: ${_W_url}\nDownloaded: ${_W_gotsha256sum}\nExpected: ${_W_vs_wantsum}\n\nThis is often the result of an updated package such as vcrun2019.\nIf you are willing to accept the risk, you can bypass this check.\nAlternatively, you may use the --force option to ignore this check entirely.\n\nContinue anyway?"
        fi
```

**Unattended CLI accepts prompts** — `winetricks:205-208`

In the non-GUI CLI case, an unattended prompt logs progress and continues.

```bash
        none)
            if [ -n "${_W_timeout}" ]; then
                # -t / TMOUT don't seem to be portable, so just assume yes in unattended mode
                w_info "Unattended mode, not prompting for confirmation"
```

**Download and run .NET** — `winetricks:9587-9597`

The installer path downloads and uses the .NET 4.8 executable inside Wine, with no independent check before invocation.

```bash
    # Official version. See https://dotnet.microsoft.com/download/dotnet-framework/net48
    w_download https://download.visualstudio.microsoft.com/download/pr/7afca223-55d2-470a-8edc-6a1739ae3252/abd170b4b0ec15ad0222a809b761a036/ndp48-x86-x64-allos-enu.exe 95889d6de3f2070c07790ad6cf2000d33d9a1bdfc6a381725ab82ab1c314fd53

    w_call remove_mono internal

    w_call dotnet40
    w_set_winver win7

    w_try_cd "${W_CACHE}/${W_PACKAGE}"

    WINEDLLOVERRIDES=fusion=b w_try_ms_installer "${WINE}" "${file1}" ${W_OPT_UNATTENDED:+/sfxlang:1027 /q /norestart}
```

#### Validation

The installer invokes `-q` for the four fixed verbs and Winetricks defaults to non-GUI mode. The fresh-download check leads to a continuation on mismatch. MTGO's separate extraction hashes are checked after the .NET verb has run.

Validation method: Static source trace

**Unattended option** — `winetricks:5348`

The installer passes `-q`, which sets unattended behavior through this option.

```bash
        -q|--unattended) winetricks_set_unattended 1 ;;
```

**Downloaded payload verification** — `winetricks:1695-1697`

Successful download paths pass the newly fetched file to the shared checksum verifier.

```bash
    if test "${_W_sum}" && test ! "${checksum_ok}"; then
        w_verify_shasum "${_W_sum}" "${_W_cache}/${_W_file}"
    fi
```

**SHA-256 mismatch prompts to continue** — `winetricks:1241-1247`

The integrity failure goes through the general continuation prompt instead of a mandatory error.

```bash
    w_get_sha256sum "${_W_vs_file}"
    if [ "${_W_gotsha256sum}"x != "${_W_vs_wantsum}"x ] ; then
        if [ "${WINETRICKS_FORCE}" = 1 ]; then
            w_warn "sha256sum mismatch! However --force was used, so trying anyway. Caveat emptor."
        else
            w_askpermission "SHA256 mismatch!\n\nURL: ${_W_url}\nDownloaded: ${_W_gotsha256sum}\nExpected: ${_W_vs_wantsum}\n\nThis is often the result of an updated package such as vcrun2019.\nIf you are willing to accept the risk, you can bypass this check.\nAlternatively, you may use the --force option to ignore this check entirely.\n\nContinue anyway?"
        fi
```

**Unattended CLI accepts prompts** — `winetricks:205-208`

In the non-GUI CLI case, an unattended prompt logs progress and continues.

```bash
        none)
            if [ -n "${_W_timeout}" ]; then
                # -t / TMOUT don't seem to be portable, so just assume yes in unattended mode
                w_info "Unattended mode, not prompting for confirmation"
```

**Download and run .NET** — `winetricks:9587-9597`

The installer path downloads and uses the .NET 4.8 executable inside Wine, with no independent check before invocation.

```bash
    # Official version. See https://dotnet.microsoft.com/download/dotnet-framework/net48
    w_download https://download.visualstudio.microsoft.com/download/pr/7afca223-55d2-470a-8edc-6a1739ae3252/abd170b4b0ec15ad0222a809b761a036/ndp48-x86-x64-allos-enu.exe 95889d6de3f2070c07790ad6cf2000d33d9a1bdfc6a381725ab82ab1c314fd53

    w_call remove_mono internal

    w_call dotnet40
    w_set_winver win7

    w_try_cd "${W_CACHE}/${W_PACKAGE}"

    WINEDLLOVERRIDES=fusion=b w_try_ms_installer "${WINE}" "${file1}" ${W_OPT_UNATTENDED:+/sfxlang:1027 /q /norestart}
```

Counterevidence and remaining uncertainty:
- The primary URLs use HTTPS.
- All 13 audited primary payloads matched the hashes in the pinned source.

Limitations:
- This is a source-validated broken control. No substituted download was supplied or executed.

#### Dataflow

The canonical finding records the affected path at winetricks:5348, winetricks:1695-1697, winetricks:1241-1247, winetricks:205-208, winetricks:9587-9597, but no expanded source-to-sink narrative was recorded.

- **Source:** Fresh Winetricks package response

- **Sink:** Windows installer execution under Wine or host CAB parser

- **Outcome:** The mismatched dependency is consumed with the user's deployment authority.

**Unattended option** — `winetricks:5348`

The installer passes `-q`, which sets unattended behavior through this option.

```bash
        -q|--unattended) winetricks_set_unattended 1 ;;
```

**Downloaded payload verification** — `winetricks:1695-1697`

Successful download paths pass the newly fetched file to the shared checksum verifier.

```bash
    if test "${_W_sum}" && test ! "${checksum_ok}"; then
        w_verify_shasum "${_W_sum}" "${_W_cache}/${_W_file}"
    fi
```

**SHA-256 mismatch prompts to continue** — `winetricks:1241-1247`

The integrity failure goes through the general continuation prompt instead of a mandatory error.

```bash
    w_get_sha256sum "${_W_vs_file}"
    if [ "${_W_gotsha256sum}"x != "${_W_vs_wantsum}"x ] ; then
        if [ "${WINETRICKS_FORCE}" = 1 ]; then
            w_warn "sha256sum mismatch! However --force was used, so trying anyway. Caveat emptor."
        else
            w_askpermission "SHA256 mismatch!\n\nURL: ${_W_url}\nDownloaded: ${_W_gotsha256sum}\nExpected: ${_W_vs_wantsum}\n\nThis is often the result of an updated package such as vcrun2019.\nIf you are willing to accept the risk, you can bypass this check.\nAlternatively, you may use the --force option to ignore this check entirely.\n\nContinue anyway?"
        fi
```

**Unattended CLI accepts prompts** — `winetricks:205-208`

In the non-GUI CLI case, an unattended prompt logs progress and continues.

```bash
        none)
            if [ -n "${_W_timeout}" ]; then
                # -t / TMOUT don't seem to be portable, so just assume yes in unattended mode
                w_info "Unattended mode, not prompting for confirmation"
```

**Download and run .NET** — `winetricks:9587-9597`

The installer path downloads and uses the .NET 4.8 executable inside Wine, with no independent check before invocation.

```bash
    # Official version. See https://dotnet.microsoft.com/download/dotnet-framework/net48
    w_download https://download.visualstudio.microsoft.com/download/pr/7afca223-55d2-470a-8edc-6a1739ae3252/abd170b4b0ec15ad0222a809b761a036/ndp48-x86-x64-allos-enu.exe 95889d6de3f2070c07790ad6cf2000d33d9a1bdfc6a381725ab82ab1c314fd53

    w_call remove_mono internal

    w_call dotnet40
    w_set_winver win7

    w_try_cd "${W_CACHE}/${W_PACKAGE}"

    WINEDLLOVERRIDES=fusion=b w_try_ms_installer "${WINE}" "${file1}" ${W_OPT_UNATTENDED:+/sfxlang:1027 /q /norestart}
```

#### Reachability

A downstream source or delivery compromise could change bytes consumed during a normal install. Startup and interactive approval are unnecessary once the .NET or fonts step reaches the unattended mismatch path.

- **Attacker:** Actor able to control one of the dependency download responses

- **Outcome:** The mismatched dependency is consumed with the user's deployment authority.

#### Severity

**High** — The actual installer uses unattended mode for fonts and .NET. An attacker who can replace a response could reach an execution or native archive-parsing boundary. HTTPS constrains ordinary on-path tampering.

Additional runtime or deployment evidence could raise or lower this severity.

#### Remediation

Require a fail-closed checksum gate for all MTGO-reachable payloads before extraction or execution. Use a reviewed offline dependency cache with network fallback disabled or a vetted integration that makes checksum mismatches fatal.

Tests:
- A changed file must stop before the recipe opens or launches it, even in unattended mode.
- A matching package must remain usable.

<a id="finding-2"></a>

### [2] MetalSharp’s release build consumes dependency archives without verifying their bytes

| Field | Value |
| --- | --- |
| Severity | medium |
| Confidence | high |
| Confidence rationale | The build helper executes or stages input derived from unverified archives. The separate Gecko download and checks show a mismatch between the files hashed and the files consumed. |
| Category | Supply-chain integrity |
| CWE | CWE-494 |
| Affected lines | MetalSharp-Wine-7.0/scripts/build-deps.sh:38-45, MetalSharp-Wine-7.0/scripts/build-deps.sh:64-69, MetalSharp-Wine-7.0/scripts/fetch-addons.sh:23-33 |

#### Summary

The v7.0 packaging source accepts any nonempty dependency cache entry or downloads an archive and builds it. It checks Gecko MSI digests while staging separate Gecko archives that do not pass those checks.

#### Root Cause

`build-deps.sh` uses a nonempty file or a network result as a build input and dispatches it to configure or build tooling. `fetch-addons.sh` verifies the MSI representations but extracts separate `.tar.xz` inputs.

**Accept non-empty cache or download archive** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:38-45`

The build extracts an archive from a third-party host or a nonempty local cache without checking a digest or signature. The result can supply configure code.

```bash
fetch() {  # fetch <pkg> -> sets S to the extracted source dir
  local f=$DL/$1-${URL[$1]:t}
  [[ -s $f ]] || curl -fL --retry 3 -o $f ${URL[$1]}
  rm -rf $SRC/$1 && mkdir -p $SRC/$1 && tar -xf $f -C $SRC/$1
  S=$(echo $SRC/$1/*(/[1]))
  B=$BLD/$1; rm -rf $B; mkdir -p $B
}
ac() { (cd $B && $S/configure --prefix=$PREFIX --disable-dependency-tracking "$@" && make -j$JOBS && make install) }
```

**Build consumes fetched content** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:64-69`

The arm64 dependency build dispatches fetched archives to their package-specific build steps.

```bash
build() {
  [[ $1 == syspc ]] && { syspc; return; }
  fetch $1
  case $1 in
    libpng)   ac --disable-static ;;
    freetype) ac --disable-static --with-png=yes --with-zlib=yes --with-bzip2=yes --with-harfbuzz=no --with-brotli=no ;;
```

**Hash MSI and extract the separate tar archive** — `MetalSharp-Wine-7.0/scripts/fetch-addons.sh:23-33`

The only Gecko digest checks apply to MSI files. The release stages the separately fetched, unchecked Gecko tar contents.

```bash
for a in x86 x86_64; do
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.tar.xz
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.msi
done
check wine-gecko-$GECKO-x86.msi 26cecc47706b091908f7f814bddb074c61beb8063318e9efc5a7f789857793d6
check wine-gecko-$GECKO-x86_64.msi e590b7d988a32d6aa4cf1d8aa3aa3d33766fdd4cf4c89c2dcc2095ecb28d066f

S=$ROOT/install/share/wine
rm -rf $S/mono $S/gecko; mkdir -p $S/mono $S/gecko
tar -xf $D/wine-mono-$MONO-arm64.tar.xz -C $S/mono
for a in x86 x86_64; do tar -xf $D/wine-gecko-$GECKO-$a.tar.xz -C $S/gecko; done
```

#### Validation

The referenced build chain uses the host dependency builder and packages the resulting artifacts. Gecko archive extraction populates the installed resources. The release's Apple signature authenticates the shipped bundle, without authenticating those build inputs individually.

Validation method: Static source trace

**Accept non-empty cache or download archive** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:38-45`

The build extracts an archive from a third-party host or a nonempty local cache without checking a digest or signature. The result can supply configure code.

```bash
fetch() {  # fetch <pkg> -> sets S to the extracted source dir
  local f=$DL/$1-${URL[$1]:t}
  [[ -s $f ]] || curl -fL --retry 3 -o $f ${URL[$1]}
  rm -rf $SRC/$1 && mkdir -p $SRC/$1 && tar -xf $f -C $SRC/$1
  S=$(echo $SRC/$1/*(/[1]))
  B=$BLD/$1; rm -rf $B; mkdir -p $B
}
ac() { (cd $B && $S/configure --prefix=$PREFIX --disable-dependency-tracking "$@" && make -j$JOBS && make install) }
```

**Build consumes fetched content** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:64-69`

The arm64 dependency build dispatches fetched archives to their package-specific build steps.

```bash
build() {
  [[ $1 == syspc ]] && { syspc; return; }
  fetch $1
  case $1 in
    libpng)   ac --disable-static ;;
    freetype) ac --disable-static --with-png=yes --with-zlib=yes --with-bzip2=yes --with-harfbuzz=no --with-brotli=no ;;
```

**Hash MSI and extract the separate tar archive** — `MetalSharp-Wine-7.0/scripts/fetch-addons.sh:23-33`

The only Gecko digest checks apply to MSI files. The release stages the separately fetched, unchecked Gecko tar contents.

```bash
for a in x86 x86_64; do
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.tar.xz
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.msi
done
check wine-gecko-$GECKO-x86.msi 26cecc47706b091908f7f814bddb074c61beb8063318e9efc5a7f789857793d6
check wine-gecko-$GECKO-x86_64.msi e590b7d988a32d6aa4cf1d8aa3aa3d33766fdd4cf4c89c2dcc2095ecb28d066f

S=$ROOT/install/share/wine
rm -rf $S/mono $S/gecko; mkdir -p $S/mono $S/gecko
tar -xf $D/wine-mono-$MONO-arm64.tar.xz -C $S/mono
for a in x86 x86_64; do tar -xf $D/wine-gecko-$GECKO-$a.tar.xz -C $S/gecko; done
```

Counterevidence and remaining uncertainty:
- The shipping ZIP was verified against its pinned digest and Developer ID. The Mono archive and Gecko MSI files do have hash checks.
- No observed infection or modified dependency input was established.

Limitations:
- The published build execution and exact cache inputs could not be reconstructed from the tag archive.

#### Dataflow

The canonical finding records the affected path at MetalSharp-Wine-7.0/scripts/build-deps.sh:38-45, MetalSharp-Wine-7.0/scripts/build-deps.sh:64-69, MetalSharp-Wine-7.0/scripts/fetch-addons.sh:23-33, but no expanded source-to-sink narrative was recorded.

- **Source:** Third-party dependency archive or supplier build cache

- **Sink:** Build script execution or distribution in the signed Wine package

- **Outcome:** Unchecked code can be incorporated into a future release package.

**Accept non-empty cache or download archive** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:38-45`

The build extracts an archive from a third-party host or a nonempty local cache without checking a digest or signature. The result can supply configure code.

```bash
fetch() {  # fetch <pkg> -> sets S to the extracted source dir
  local f=$DL/$1-${URL[$1]:t}
  [[ -s $f ]] || curl -fL --retry 3 -o $f ${URL[$1]}
  rm -rf $SRC/$1 && mkdir -p $SRC/$1 && tar -xf $f -C $SRC/$1
  S=$(echo $SRC/$1/*(/[1]))
  B=$BLD/$1; rm -rf $B; mkdir -p $B
}
ac() { (cd $B && $S/configure --prefix=$PREFIX --disable-dependency-tracking "$@" && make -j$JOBS && make install) }
```

**Build consumes fetched content** — `MetalSharp-Wine-7.0/scripts/build-deps.sh:64-69`

The arm64 dependency build dispatches fetched archives to their package-specific build steps.

```bash
build() {
  [[ $1 == syspc ]] && { syspc; return; }
  fetch $1
  case $1 in
    libpng)   ac --disable-static ;;
    freetype) ac --disable-static --with-png=yes --with-zlib=yes --with-bzip2=yes --with-harfbuzz=no --with-brotli=no ;;
```

**Hash MSI and extract the separate tar archive** — `MetalSharp-Wine-7.0/scripts/fetch-addons.sh:23-33`

The only Gecko digest checks apply to MSI files. The release stages the separately fetched, unchecked Gecko tar contents.

```bash
for a in x86 x86_64; do
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.tar.xz
  fetch https://dl.winehq.org/wine/wine-gecko/$GECKO wine-gecko-$GECKO-$a.msi
done
check wine-gecko-$GECKO-x86.msi 26cecc47706b091908f7f814bddb074c61beb8063318e9efc5a7f789857793d6
check wine-gecko-$GECKO-x86_64.msi e590b7d988a32d6aa4cf1d8aa3aa3d33766fdd4cf4c89c2dcc2095ecb28d066f

S=$ROOT/install/share/wine
rm -rf $S/mono $S/gecko; mkdir -p $S/mono $S/gecko
tar -xf $D/wine-mono-$MONO-arm64.tar.xz -C $S/mono
for a in x86 x86_64; do tar -xf $D/wine-gecko-$GECKO-$a.tar.xz -C $S/gecko; done
```

#### Reachability

A compromised third-party release host or contaminated build cache can introduce unchecked bytes into a future supplier build.

- **Attacker:** Actor able to modify a build dependency response or its cache

- **Outcome:** Unchecked code can be incorporated into a future release package.

#### Severity

**Medium** — The build inputs can affect code that is later distributed as signed. The upstream build or a dependency source must be influenced. The installer’s pin protects against replacing the already-reviewed release with a different ZIP.

Additional runtime or deployment evidence could raise or lower this severity.

#### Remediation

Verify a reviewed cryptographic digest or origin signature for each exact archive before extraction, including cached archives and the Gecko tar files actually bundled. Record immutable component versions and attested build provenance for release artifacts.

Tests:
- A changed cache entry and a tarball differing from the approved digest must both fail before extraction.
- A build from verified archives should produce a component manifest that can be reconciled with the published artifact.

<a id="finding-3"></a>

### [3] Existing Winetricks auto-update settings can replace and execute the pinned script

| Field | Value |
| --- | --- |
| Severity | medium |
| Confidence | high |
| Confidence rationale | The ordinary initialization and config check lead directly to an unpinned download and execution of the updated path. |
| Category | Supply-chain integrity |
| CWE | CWE-494 |
| Affected lines | winetricks:4991, winetricks:3102-3106, winetricks:1435, winetricks:1459-1462 |

#### Summary

Winetricks can bypass the installer's script pin after first execution. When an existing user preference enables auto-update, the normal startup version check can replace the verified script with unverified branch content.

#### Root Cause

Startup invokes `winetricks_latest_version_check`. The auto-update branch accepts different-version metadata, and `winetricks_selfupdate` downloads the moving `master` script with no checksum, overwrites itself and invokes the replacement.

**Ordinary startup checks the upstream version** — `winetricks:4991`

Normal Winetricks initialization enters the version-check path.

```bash
    winetricks_latest_version_check
```

**Preference triggers self-update** — `winetricks:3102-3106`

An existing auto-update marker causes the path to update when a different release is observed.

```bash
        if [ -f "${WINETRICKS_CONFIG}/enable-auto-update" ] ; then
            w_info "You are running winetricks-${WINETRICKS_VERSION}."
            w_info "New upstream release winetricks-${latest_version} is available."
            w_info "auto-update enabled: running winetricks_selfupdate"
            winetricks_selfupdate
```

**Unpinned replacement script** — `winetricks:1435`

The self-updater takes the script from a mutable upstream branch and supplies an empty checksum.

```bash
    w_download_to "${_W_tmpdir}" https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks "" "${_W_filename}"
```

**Overwrite and execute replacement** — `winetricks:1459-1462`

The downloaded replacement overwrites the verified path and is immediately invoked for its version.

```bash
    w_try mv "${_W_update_file}" "$0"
    w_try chmod +x "$0"

    w_warn "Update finished! The current version is $($0 -V). Use 'winetricks --update-rollback' to return to the previous version."
```

#### Validation

The MTGO invocation does not isolate or disable the version-check setting. Source paths show the preference gate and immediate execution of the downloaded script.

Validation method: Static source trace

**Ordinary startup checks the upstream version** — `winetricks:4991`

Normal Winetricks initialization enters the version-check path.

```bash
    winetricks_latest_version_check
```

**Preference triggers self-update** — `winetricks:3102-3106`

An existing auto-update marker causes the path to update when a different release is observed.

```bash
        if [ -f "${WINETRICKS_CONFIG}/enable-auto-update" ] ; then
            w_info "You are running winetricks-${WINETRICKS_VERSION}."
            w_info "New upstream release winetricks-${latest_version} is available."
            w_info "auto-update enabled: running winetricks_selfupdate"
            winetricks_selfupdate
```

**Unpinned replacement script** — `winetricks:1435`

The self-updater takes the script from a mutable upstream branch and supplies an empty checksum.

```bash
    w_download_to "${_W_tmpdir}" https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks "" "${_W_filename}"
```

**Overwrite and execute replacement** — `winetricks:1459-1462`

The downloaded replacement overwrites the verified path and is immediately invoked for its version.

```bash
    w_try mv "${_W_update_file}" "$0"
    w_try chmod +x "$0"

    w_warn "Update finished! The current version is $($0 -V). Use 'winetricks --update-rollback' to return to the previous version."
```

Counterevidence and remaining uncertainty:
- A clean profile does not enable auto-update by default.
- Updates normally use the upstream GitHub HTTPS endpoint.

Limitations:
- No user preference was changed and no live self-update was invoked.

#### Dataflow

The canonical finding records the affected path at winetricks:4991, winetricks:3102-3106, winetricks:1435, winetricks:1459-1462, but no expanded source-to-sink narrative was recorded.

- **Source:** Upstream version metadata and branch source

- **Sink:** Execution of the replacement host shell script

- **Outcome:** The replacement runs without satisfying the installer pin.

**Ordinary startup checks the upstream version** — `winetricks:4991`

Normal Winetricks initialization enters the version-check path.

```bash
    winetricks_latest_version_check
```

**Preference triggers self-update** — `winetricks:3102-3106`

An existing auto-update marker causes the path to update when a different release is observed.

```bash
        if [ -f "${WINETRICKS_CONFIG}/enable-auto-update" ] ; then
            w_info "You are running winetricks-${WINETRICKS_VERSION}."
            w_info "New upstream release winetricks-${latest_version} is available."
            w_info "auto-update enabled: running winetricks_selfupdate"
            winetricks_selfupdate
```

**Unpinned replacement script** — `winetricks:1435`

The self-updater takes the script from a mutable upstream branch and supplies an empty checksum.

```bash
    w_download_to "${_W_tmpdir}" https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks "" "${_W_filename}"
```

**Overwrite and execute replacement** — `winetricks:1459-1462`

The downloaded replacement overwrites the verified path and is immediately invoked for its version.

```bash
    w_try mv "${_W_update_file}" "$0"
    w_try chmod +x "$0"

    w_warn "Update finished! The current version is $($0 -V). Use 'winetricks --update-rollback' to return to the previous version."
```

#### Reachability

On a Mac with existing Winetricks auto-update enabled, a version change could cause ordinary MTGO setup to run a mutable script outside the installer's verified revision.

- **Attacker:** Actor able to affect the named upstream update branch or its delivery

- **Outcome:** The replacement runs without satisfying the installer pin.

#### Severity

**Medium** — The replacement is host shell code, but reaching the path requires inherited auto-update opt-in and a different published version.

Additional runtime or deployment evidence could raise or lower this severity.

#### Remediation

Disable Winetricks self-updates and the latest-version check for every MTGO invocation. Use a dedicated Winetricks configuration and postinstall directory to avoid inherited hooks.

Tests:
- A destination with existing auto-update opt-in must not issue a replacement-script request or change the verified script.
