# Samsung Root Managers

Continuously-rebuilt **KernelSU Next** and **BakaSU** manager apps patched to run
on the **Samsung Galaxy S26 Ultra** (SM-S948U1 · One UI 9.5 · Android 17 ·
Knox 3.15 · kernel `6.12.69-android16-6`, 4K pages), via LKM late-load.

Each backend is tracked against its upstream and rebuilt automatically whenever
upstream changes, then published to its own rolling GitHub release.

## Releases

| Backend | Rolling release | Upstream |
| --- | --- | --- |
| KernelSU Next (Samsung) | [`kernelsu-next-samsung`](../../releases/tag/kernelsu-next-samsung) | [KernelSU-Next/KernelSU-Next@dev](https://github.com/KernelSU-Next/KernelSU-Next/tree/dev) |
| BakaSU (Samsung) | [`bakasu-samsung`](../../releases/tag/bakasu-samsung) | [Baka-SU/BakaSU@main](https://github.com/Baka-SU/BakaSU/tree/main) |

Each release always holds the **current** build's outputs:

- the manager **APK** (`arm64-v8a` is the one for the phone),
- the `ksud` **daemon** binaries (one per target triple),
- the **`.ko`** kernel modules for every supported KMI (the S26 Ultra uses
  `android16-6.12_kernelsu.ko`),
- a `SHA256SUMS`.

Logs and build-mapping files are **not** attached.

## S25 Ultra: phone-tested diabl0w build

The manual [Build diabl0w KernelSU (S25 Ultra)](../../actions/workflows/build-diabl0w.yml)
workflow builds the complete `diabl0w/KernelSU` implementation at
`76a088c5fbff0ec0e5e2a14372e892c1e06da319`, plus
`patches/diabl0w-selinux-hide-timing.patch` (backporting upstream KernelSU PRs
`#3936`, `#3964`, `#3969`, and `#3981` so `my_setprocattr` parses contexts once
against the backup policy and avoids the App Zygote A−B timing asymmetry). This
base revision was tested on an SM-S9380 running `6.6.98-android15-8` with 4K
pages: root and the existing Zygisk Next, LSPosed and HMA modules worked. It
avoids the global `faccessat` / `newfstatat` kprobes in our other backends. Its
existing DEFEX branch bypass also preserves our policy of allowing all tasks,
including `ch_zygote`; the BakaSU/Next patches are deliberately not applied.

Run it from Actions and download **`diabl0w-s25u-bundle`** from that run. It
contains the matched ARM64 manager APK, `ksud` with the newly built
`android15-6.6` module embedded, the standalone `.ko`, and `build-info.txt`.
The workflow checks that the APK's certificate matches the driver's expected
certificate and that its bundled daemon matches the standalone `ksud`.
Outputs are Actions artifacts; this workflow does not publish a release or
change the two automatic rolling backends.

This backend uses its own stable `keystores/diabl0w.jks` key (alias `diabl0w`,
password `samsung-diabl0w`), following this repository's public self-rooting key
convention. Its manager uses `me.weishu.kernelsu` but has a different signature
from upstream, so it cannot update an installed upstream manager in place.
Keep this APK and daemon together when planning a reboot-based switch.

**Never hot-unload this driver.** The pinned upstream teardown does not restore
all kernel branches; use a full reboot to switch or recover. A full reboot
also clears temporary root. Reload the local `ksud` through GhostSam and soft
reboot Android to start the modules. The tested upstream build removed the
native syscall timing alarms, but Duck Detector still reported an experimental
SELinux timing anomaly and active ADB. Recompilation alone does not resolve
those findings; this new signing/build combination still needs its own device
test before it can be described as hardware-validated.

## Automatic backend updates

The [**Samsung backend refresh**](../../actions/workflows/samsung-refresh.yml)
workflow runs daily (04:36 UTC). It checks the upstream KernelSU-Next and BakaSU
commits and, when a source changes:

1. mirrors that upstream commit into the `upstream-kernelsu-next` /
   `upstream-bakasu` branch,
2. re-applies the Galaxy S26 Ultra patch set from `patches/`,
3. rebuilds that backend's manager + `ksud` + `.ko` the same way its own CI does,
   signing with that backend's **own** certificate,
4. updates **only the changed** backend's rolling release (assets + notes).

If no upstream changed, the workflow only refreshes the *"Last successful
workflow run"* timestamp in each release's notes. If only one changed, the other
release is left untouched.

Between daily runs, the [**Upstream watch**](../../actions/workflows/upstream-watch.yml)
workflow polls upstream every 5 minutes and triggers a rebuild of a changed
backend once its upstream has been **quiet for 10 minutes** — each new commit
resets that timer, so a burst of commits produces a single rebuild.

Full design and maintenance notes: [`tools/backend-refresh/README.md`](tools/backend-refresh/README.md).

## Why two certificates

The two managers are signed with **different** keys on purpose. Signing both with
the same certificate makes BakaSU's *Dynamic Manager* registration collide — a
certificate that already matches a built-in manager key can never occupy the
dynamic slot — so the two managers can't both be registered at once. Distinct
certs fix that.

## Install (Galaxy S26 Ultra)

1. Download the `arm64-v8a` APK from the release you want and install it.
   Uninstall any previous copy of that manager first — these builds use a
   different signing key than the upstream app, so Android rejects an in-place
   update.
2. Late-load the matching `android16-6.12_kernelsu.ko` (e.g. with DirtyFrag),
   then **fully reboot and re-load** before relying on it. A manager update alone
   does not replace the loaded kernel module.

Both managers can be installed side by side.

## Repository layout

```
patches/                 Samsung (S26 Ultra) patch set per backend
keystores/               one signing keystore per backend (distinct certs)
state/                   last-built provenance per backend (drives release notes)
tools/backend-refresh/   detection, source-prep, release scripts + docs
.github/workflows/
  samsung-refresh.yml        daily orchestrator (detect / mirror / release)
  upstream-watch.yml         5-minute poller with 10-minute debounce
  build-kernelsu-next.yml    reusable build for KernelSU Next
  build-bakasu.yml           reusable build for BakaSU
```

## Disclaimer

These are automated builds and are **not** hardware-validated by CI. Rooting a
Samsung device carries real bootloop/Knox risk; the on-device result is your
responsibility.
