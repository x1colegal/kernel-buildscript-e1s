# Samsung Galaxy S24 Exynos — kernel and SukiSU Nova builds

[![EZIF kernel](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_ezif_sukisu.yml/badge.svg)](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_ezif_sukisu.yml)
[![Manager](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_sukisu_manager.yml/badge.svg)](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_sukisu_manager.yml)

Independent fork of [dx4m/kernel-buildscript-e1s](https://github.com/dx4m/kernel-buildscript-e1s), maintained by x1colegal for the Samsung Galaxy S24 Exynos (SM-S921B, e1s). This is not an official Samsung or SukiSU Nova project.

## What this repository contains

- Original kernel build scripts and generic build workflows inherited from dx4m.
- A dedicated EZIF kernel workflow with SukiSU Nova built in.
- A separate ARM64 Manager and ksud workflow targeting UAPI 7.
- Build-time patches, source references, diagnostics and licensing information.

The complete Samsung kernel and SukiSU Nova sources are fetched during builds, rather than duplicated in this repository.

## Dedicated workflows

| Workflow | Purpose | Trigger |
| --- | --- | --- |
| [Build SukiSU Nova for EZIF](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_ezif_sukisu.yml) | SM-S921B EZIF kernel | Manual |
| [Build SukiSU Nova Manager (UAPI 7)](https://github.com/x1colegal/kernel-buildscript-e1s/actions/workflows/build_sukisu_manager.yml) | ARM64 userspace and debug APK | Manual or changes to its workflow |

Open Actions, select the workflow, choose Run workflow and download artifacts from the individual run page. These dedicated workflows upload Actions artifacts, not automatic GitHub Releases.

## EZIF kernel

- Samsung source: [dx4m/android-kernel-samsung-e1s at dbb1ce4](https://github.com/dx4m/android-kernel-samsung-e1s/tree/dbb1ce47f0ea615acb2a8e70555c5347206016c6).
- Firmware patch level: EZIF, checked against the source Makefile.
- SukiSU Nova: built-in integration using the upstream setup script and builtin branch; the resolved revision is recorded in diagnostics, not pinned by this workflow.
- SUSFS enabled; BBG disabled.
- SELinux hotfix: guards against an unavailable initial policy, defers rule installation and gates SID/credential initialization. This is a local experimental modification, not an upstream fix.
- KSU_DEBUG enabled and MODULE_SIG_PROTECT disabled for diagnostics and module compatibility. These changes alter security properties.
- Persistent ccache (2 GB limit), with cache statistics and a fixed build timestamp.

Artifacts:

| Name | Contents |
| --- | --- |
| SM-S921B-EZIF-SukiSU-Nova | boot.img, boot.img.tar, AK3-Kernel.zip, SHA256SUMS.txt |
| EZIF-diagnostics | Kernel configuration, Module.symvers, module list, SukiSU revision and patched kernel-side sources, cache statistics |

A previous build ([run #7](https://github.com/x1colegal/kernel-buildscript-e1s/actions/runs/51502789176)) booted on the maintainer's SM-S921B and restored Wi-Fi and Manager recognition. This is not a guarantee for other builds or devices. Module startup and installation subsequently exposed a userspace UAPI mismatch.

## Manager and ksud

The kernel reported UAPI 7 while the installed official userspace reported UAPI 6:

```text
UAPI version mismatch: kernel=7, ksud=6. Please update KernelSU!
```

The independent Manager workflow targets this mismatch without rebuilding the kernel.

- Upstream: [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova).
- Exact source revision: [4d2be92086794b33afad813e7e032dab99a97623](https://github.com/SukiSU-Nova/SukiSU-Nova/tree/4d2be92086794b33afad813e7e032dab99a97623).
- [Manager source](https://github.com/SukiSU-Nova/SukiSU-Nova/tree/4d2be92086794b33afad813e7e032dab99a97623/manager) and [ksud source](https://github.com/SukiSU-Nova/SukiSU-Nova/tree/4d2be92086794b33afad813e7e032dab99a97623/userspace/ksud).
- The workflow checks UAPI 7 in the upstream header, restricts the Manager to ARM64, builds ksud with Rust and embeds it as libksud.so.
- Java 21, Android SDK 37.2, NDK 30.0.16248370 and Gradle are used by the current recipe. SDK availability and successful compilation are not guaranteed.
- The APK is a debug build signed with a debug certificate, not the official SukiSU signing key. Android may reject an in-place update of the official APK, and the kernel may reject the new Manager certificate. UAPI compatibility alone does not establish Manager authorization or full functionality.

| Artifact | Intended contents |
| --- | --- |
| ksud-arm64-uapi7 | ARM64 ksud, license and source archive |
| Manager-arm64-uapi7-debug | Debug APK, certificate report, source revision, checksums, license and source archive |
| SukiSU-Nova-Source | Source archive and SHA-256 checksum |

The source archive is prepared before toolchain installation and contains tracked upstream files, submodule files, the local Gradle modification, build workflow, revision metadata and upstream license notices. Artifact creation and device compatibility must be checked for each run; a successful source upload does not establish a successful binary build.

## Local kernel builds (generic upstream scripts)

Use Linux with sufficient storage (approximately 100 GB or more recommended). Install dependencies with the inherited install_dep.sh script.

```sh
git clone https://github.com/x1colegal/kernel-buildscript-e1s.git
cd kernel-buildscript-e1s
chmod +x *.sh
./install_dep.sh
./setup_buildchain.sh --enable-suki --enable-susfs
./build_kernel.sh
```

Other inherited options include --enable-ksu, --enable-ksu-next, --disable-ksu, --disable-susfs and --cleanKernel. Consult each script's --help. Generic local builds do not automatically apply the dedicated EZIF workflow's pinning, hotfix or cache changes.

## Compatibility and safety

Only the SM-S921B EZIF configuration is the target of the dedicated kernel workflow. Other firmware, models and inherited workflows are not validated by this project. Keep original boot and init_boot images and a working recovery method. Do not assume that flashing a kernel removes an existing Magisk installation in init_boot. Verify checksums and firmware compatibility before flashing. Root, modified boot images and disabled protections can affect security, Knox and device functionality.

## Licensing and corresponding source

- Repository build scripts and local modifications: [GNU GPL v3](LICENSE).
- SukiSU Nova Manager and ksud: upstream [GNU GPL v3](LICENSE_MANAGER), copied verbatim from the pinned upstream revision. This file is not a new license or a claim of ownership.
- Samsung/Linux kernel, SUSFS, dependencies and other upstream components retain their own applicable licenses and copyright notices. The repository license does not relicense third-party components.
- Manager/ksud artifacts are intended to carry their corresponding source archive and build recipe. Preserve these together when redistributing binaries, including applicable notices and any further changes.
- Kernel source references and local patch recipes are documented above; diagnostics contain additional build-specific material. These references and diagnostics alone are not a guarantee of complete corresponding source for every kernel binary. Anyone redistributing a kernel must ensure the exact corresponding source and required build scripts are available under the applicable licenses.
- Actions artifacts expire. If distributing binaries elsewhere, retain and provide the corresponding source for the applicable distribution period; do not rely solely on expiring links.

## Credits and upstream projects

- [dx4m](https://github.com/dx4m) — original S24 build scripts and kernel source repository.
- [Samsung Open Source Release Center](https://opensource.samsung.com/) — Samsung kernel sources.
- [Luciiuss](https://github.com/Luciiuss) — earlier build scripts and kernel work.
- [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova), [KernelSU](https://github.com/tiann/KernelSU), [KernelSU-Next](https://github.com/pershoot/KernelSU-Next) and [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) — upstream root and filesystem projects.
- [AOSP](https://android.googlesource.com/kernel/manifest/) — Android kernel build infrastructure.
- x1colegal — fork maintenance, EZIF workflow adaptations and independent userspace build recipe.

Report fork-specific build problems in this repository's [Issues](https://github.com/x1colegal/kernel-buildscript-e1s/issues), including the workflow run, firmware and relevant logs.
