# NeronDrop · AirDrop on Android

English · [Русский](README.ru.md) · [Protocols and test method](research/interoperability.md) · [Discussions](https://github.com/skynes/NeronDrop/discussions)

What would it take to pick a file on **any Android phone**, send it to a nearby iPhone through AirDrop, then send it back? Can the same interaction work with a Windows laptop, a Mac or a Linux desktop?

NeronDrop is a **Skynes research project** about nearby file sharing across operating systems. We want to know when devices can use their built-in sharing menus, when they need a companion app, and what can work locally without an internet connection.

> **Research, not a download.** There is no NeronDrop app or working AirDrop implementation here yet. The diagnostic patch is for review, not installation. We welcome results from any device, chipset or operating system.

## What we're investigating

| Route | Question | Evidence so far |
| --- | --- | --- |
| Android ↔ iPhone, iPad or Mac | Can Android appear as a native AirDrop peer in both directions? | [Google documents interoperability on selected devices](https://www.android.com/quick-share/with-iphone/). Our [first Android ↔ iPhone experiment](research/pixel-8-pro.md) observed BLE activity, not a transfer. |
| Android ↔ Windows | Which combinations of Quick Share clients work, and how do they differ from Windows Nearby sharing? | [Documented baselines](research/interoperability.md), no project tests yet. |
| App ↔ app | Can two implementations discover, pair and exchange files over Wi-Fi Aware without a router? | We found a gap between the Android pairing report and one Wi-Fi driver. The firmware reply is still unknown. |
| Phone ↔ browser on any OS | Can a one-use QR link support a private, offline round trip on a LAN or hotspot? | Proposed experiment for mobile and desktop browsers, including Linux. Not native AirDrop. |

## Start here

- **Testing another platform?** Follow the [interoperability guide](research/interoperability.md). A failed attempt with a clear last successful step is useful.
- **Working on Android Wi-Fi?** Read [what we found below the AirDrop share sheet](research/pixel-8-pro.md). The first case study compares three Broadcom drivers and nine firmware snapshots. Its conclusions are specific to the tested stack.
- **Building Pixel kernels?** Review the [passive diagnostic patch](patches/nan-fwcap-dev11.patch) and the [build-only recipe](research/pixel-8-pro.md#build-only-starting-point). We need a reproducible build and an ABI comparison, not a prebuilt module.

## Contribute

[Report an experiment](https://github.com/skynes/NeronDrop/issues/new/choose) · [Discuss a protocol](https://github.com/skynes/NeronDrop/discussions) · Send a pull request with a sourced correction, build recipe or device study under `research/`.

English and Russian are welcome. Use only devices you control or have permission to test. Share versions and minimal observations, not personal identifiers, raw logs, captures, credentials, firmware or binaries.

NeronDrop is independent of Apple, Google, Samsung and Microsoft. Product names identify interoperability targets, not endorsements.
