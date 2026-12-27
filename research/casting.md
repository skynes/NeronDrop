# Casting, mirroring and control: what reached the other device?

[NeronDrop](../README.md) · [Russian translation](casting.ru.md) · [Report a test](https://github.com/skynes/NeronDrop/issues/new/choose)

Sending a file leaves a copy. Casting a video can give the TV a URL to fetch. Routing audio sends sound to a speaker. Mirroring exposes a live view of the screen. A remote control may send a command without sending any media at all. The same TV can support some of these actions and reject others.

## What we tested

**26 December 2026 · Android sender case study.** We installed the experimental Neron Cast 0.5 (build 5) on a Pixel 8 Pro running NeronOS dev11. We tested the video and audio entry points, file selection flow and discovery UI. The scan finished with **zero compatible receivers found**. The casting service did not start during that run. Twelve local JUnit checks and two entry-point integration checks passed. Those results cover sender behavior, not playback on a TV or speaker.

This is a report, not a release of the sender. No receiver or protocol bridge was built for this study. For independent comparisons, use a sender you already have and identify it in the report.

## Video

| Path | Experimental sender | Missing evidence |
| --- | --- | --- |
| Google Cast / Chromecast | Discover `_googlecast._tcp` and request media playback through the Default Media Receiver. | Actual receiver session, first frame, sound and playback controls. |
| AirPlay video | Discover `_airplay._tcp` and request playback of a selected video. | Acceptance by a real Apple TV or compatible TV, playback and stop. This is not AirPlay mirroring. |
| DLNA / UPnP AV | Discover a MediaRenderer with SSDP; use `SetAVTransportURI` then `Play` on its AVTransport service. | Receiver fetch, decoding, sound and picture. An accepted command alone proves none of these. |

**A useful comparison:** play the same non-sensitive clip from a direct URL and as a local MP4. In the second case the prototype serves the selected file over temporary HTTP with byte-range support, scoped to the selected peer and Wi-Fi interface. It does not transcode. This is **not encrypted**; use only a trusted test network and disposable media. DLNA control can also reveal the media URL. Do not use private links or tokens.

If a URL works but a local file fails, check whether the receiver could reach the source before blaming its decoder. If playback starts but seeking fails, record that separately. Compare a public stream and a local file as different tests of internet dependence.

## Audio

The AirPlay 2 experiment targets speakers such as HomePod. It uses owner-approved Android playback capture for eligible media audio, not microphone input or screen video. The prototype uses a transient session and does not fall back to unencrypted audio. We tested refusal without preparation and after access was withdrawn. We have **not** verified pairing or sound on a HomePod.

Use a short spoken count at low volume. Confirm the selected speaker plays it, pause and resume, stop the session, then start local playback and confirm it stays local. Record any permission prompt or unexpected continued playback. Never post a PIN or a recording of someone else's audio.

The sender experiment used [AirBridge at a pinned revision](https://github.com/kerrybob46644-commits/AirBridge/tree/12d4fa781b86aaac6135e9279044d8a0f81fce21). Reviewing dependencies and redistribution terms, including the ALAC codec, is a separate step before sharing implementation code or builds.

## Mirroring

Miracast / Wi-Fi Display needs a working source and a compatible display. On the tested Android build, Wi-Fi Direct and the Cast settings screen were present, but `config_enableWifiDisplay` was false and `WifiDisplayAdapter` was absent. Changing the user setting alone did not register the adapter. The setting was restored.

A framework overlay for a future system build is prepared locally. **It has not been verified in a running image.** Opening settings is not a connection. AirPlay screen mirroring is a separate comparison, not part of our AirPlay video sender.

On an already supported source, show a harmless changing counter, rotate the screen, then play a test clip with audio. Check delay and sync over ten minutes. Disconnect from each end in separate runs. Check that the live image disappears, sound returns locally and Wi-Fi still works. Do not expose notifications or protected content.

## Control

A separate Android remote-control prototype targets Android TV, Samsung Tizen and LG webOS. We checked the phone UI and discovery flow, but found no TV in that run. Pairing, real key responses, reconnection and revocation on hardware remain unverified.

Use a benign action such as moving focus. Confirm the intended TV responds, not just the app. Distinguish disconnecting, forgetting a TV on the phone and revoking access on the TV. After revocation, the old session must not retain control. Pairing a remote does not demonstrate media playback.

## How to compare two systems

1. Confirm the receiver works with a known sender first. Record the receiver model, software version and mode. A TV may have separate modes for casting and mirroring.
2. Keep the receiver, network and test media constant. Change one sender or protocol at a time. Use only devices you own or have consent to test.
3. Report each stage separately: **discovered → selected → authorized → request accepted → observed output → stopped**. Mark hidden stages unknown. Report sender status separately from what you saw or heard.
4. Record a refusal or disconnect test. A different action, especially screen sharing, requires a new explicit choice.

Example (illustrative only): “A → B, local MP4. TV appeared and accepted Play. No first frame or sound. Same TV played the direct URL. Stop returned to the home screen.”

## Primary references

- Apple: [AirPlay video and screen mirroring](https://support.apple.com/en-us/102661) and [AirPlay audio](https://support.apple.com/en-us/105068).
- Google: [Cast sender and receiver roles](https://developers.google.com/cast/docs/overview) and [media playback messages](https://developers.google.com/cast/docs/media/messages).
- Open Connectivity Foundation: [UPnP MediaRenderer](https://openconnectivity.org/wp-content/uploads/2015/11/UPnP-av-MediaRenderer-Device.pdf) and [AVTransport](https://openconnectivity.org/wp-content/uploads/2015/11/UPnP-av-AVTransport-Service.pdf).
- Microsoft: [Miracast wireless displays on Windows](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/wireless-displays--miracast-), a comparison for PC sources, not evidence about the Android build.
