# NeronDrop · Devices that work together

English · [Russian translation](README.ru.md) · [File sharing](research/interoperability.md) · [Casting and control](research/casting.md) · [Discussions](https://github.com/skynes/NeronDrop/discussions)

Send a photo from an Android phone to an iPhone. Play a video on a TV. Move the sound to a speaker. Mirror a laptop screen. **Choose what to do and which device to use, without having to know the protocol.**

NeronDrop is a **Skynes research project** about communication between phones, computers, TVs, displays and speakers across vendors and operating systems. We compare native features, open standards and experimental implementations. We track what works locally, what needs another app and what requires system support.

> **Research, not a product release.** This repository contains studies, test procedures and a diagnostic patch for review. It does not ship a universal app, a receiver or the experimental Neron Cast sender.

## One device, several capabilities

A television may be able to play a video URL but not mirror your screen. A speaker may accept audio without giving the sender permission to control other devices. We track each **action, direction and device pair** separately.

| What you want to do | Technologies under study | What counts as success |
| --- | --- | --- |
| [Send a file](research/interoperability.md) | AirDrop, Quick Share, Windows Nearby sharing, local browser transfer | A copy arrives intact. Test the return direction separately. |
| [Play a video on a TV](research/casting.md#video) | Google Cast / Chromecast, AirPlay video, DLNA / UPnP AV | The chosen receiver shows the requested video with the expected sound. |
| [Route audio to a speaker](research/casting.md#audio) | AirPlay 2, including HomePod as a test target | Sound comes from the selected speaker and stops when the session ends. |
| [Mirror a screen](research/casting.md#mirroring) | Miracast / Wi-Fi Display, AirPlay screen mirroring as a comparison | The display follows live UI changes, not just the video. |
| [Control a device](research/casting.md#control) | Android TV, Samsung Tizen, LG webOS | The intended TV responds to an approved action and respects revocation. |

Our design goal is to show only relevant actions for a selected device, explain what will be shared and give the owner a clear way to stop. A failed video request must **never** silently switch to sharing the whole screen.

## File sharing across systems

| Route | Question | Evidence so far |
| --- | --- | --- |
| Android ↔ iPhone, iPad or Mac | Can Android appear as a native AirDrop peer in both directions? | [Google documents interoperability on selected devices](https://www.android.com/quick-share/with-iphone/). Our [first Android ↔ iPhone experiment](research/pixel-8-pro.md) observed BLE activity, not a transfer. |
| Android ↔ Windows | Which combinations of Quick Share clients work, and how do they differ from Windows Nearby sharing? | [Documented baselines](research/interoperability.md), no project tests yet. |
| App ↔ app | Can two implementations discover, pair and exchange files over Wi-Fi Aware without a router? | We found a gap between the Android pairing report and one Wi-Fi driver. The firmware reply is still unknown. |
| Phone ↔ browser on any OS | Can a one-use QR link support a private, offline round trip on a LAN or hotspot? | Proposed experiment for mobile and desktop browsers, including Linux. Not native AirDrop. |

## Start here

- **Have a TV, speaker or wireless display?** Compare the [sender experiments and receiver checklist](research/casting.md). Reports from stock devices and other apps are welcome. Name the sender you actually tested.
- **Testing another platform?** Follow the [interoperability guide](research/interoperability.md). A failed attempt with a clear last successful step is useful.
- **Working on Android Wi-Fi?** Read [what we found below the AirDrop share sheet](research/pixel-8-pro.md). The first case study compares three Broadcom drivers and nine firmware snapshots. Its conclusions are specific to the tested stack.
- **Building Pixel kernels?** Review the [passive diagnostic patch](patches/nan-fwcap-dev11.patch) and the [build-only recipe](research/pixel-8-pro.md#build-only-starting-point). We need a reproducible build and an ABI comparison, not a prebuilt module.

## Contribute

[Report an experiment](https://github.com/skynes/NeronDrop/issues/new/choose) · [Discuss a protocol](https://github.com/skynes/NeronDrop/discussions) · Send a pull request with a sourced correction, build recipe or device study under `research/`.

English and Russian are welcome. Use only devices you control or have permission to test. Share versions and minimal observations, not personal identifiers, raw logs, captures, credentials, firmware or binaries.

NeronDrop is independent of Apple, Google, Samsung and Microsoft. Product names identify interoperability targets, not endorsements.

## License

NeronDrop's original documentation, research reports, translations and issue templates are licensed under [CC BY-SA 4.0](LICENSE). You may share and adapt them, including commercially. Credit the authors, link to the license, indicate changes and share adaptations under the same or a compatible license.

Suggested credit: [NeronDrop by Skynes and contributors](https://github.com/skynes/NeronDrop) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The [BCM4398 driver patch](patches/README.md) is separate: our changes are licensed under [GPL-2.0-only](patches/LICENSE). Third-party material remains under its original terms.
