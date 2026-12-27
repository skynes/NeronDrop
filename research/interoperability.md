# Nearby file sharing: what exactly worked?

[NeronDrop](../README.md) · [Russian translation](interoperability.ru.md) · [Casting and device control](casting.md) · [Report a result](https://github.com/skynes/NeronDrop/issues/new/choose)

“I shared a file with an iPhone” can describe a native AirDrop transfer, two companion apps talking over Wi-Fi or a web download after scanning a QR code. All three are useful. They answer different questions.

## Products and interfaces

| User-facing feature | Reference experiment | What to record |
| --- | --- | --- |
| [Quick Share ↔ AirDrop](https://www.android.com/quick-share/with-iphone/) | Start with a listed Android model and an iPhone. Test each direction in the native pickers. | Exact model, OS, visibility mode, receiving UI and whether a QR code, web page or separate app appeared. |
| [Quick Share for Windows](https://support.google.com/android/answer/13801258?hl=en) | Compare Android ↔ Windows with the documented client for the PC. Google directs Samsung PC owners to Samsung's Quick Share app in the Microsoft Store. | PC model, app publisher (Google or Samsung), app version, network setup and whether both devices use the same account. Do not include account names. |
| [Windows Nearby sharing](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/share-things-with-nearby-devices-in-windows) | Establish a Windows ↔ Windows baseline using the built-in Share menu. | Identify the Windows setting and receiver prompt. This baseline does not establish Android compatibility. |
| Local browser session | Proposed: open a one-use QR link on the same LAN, then repeat on a local hotspot without internet. | Browser, whether a remote service was required, approval, expiry and whether the used link is rejected. Do not post the URL. |

These are **reference scenarios**, not compatibility claims for NeronDrop. Keep Mac, iPad, Linux and other devices as separate results; don't extrapolate from a phone or a similar product name.

## Standards and building blocks

| Layer | What we can test | What that does not establish |
| --- | --- | --- |
| Proximity | An app observes Bluetooth Low Energy activity correlated with a test action. | The identity of a peer or the ability to send files. |
| Local discovery | [DNS-SD, RFC 6763](https://www.rfc-editor.org/rfc/rfc6763.html) describes how to find service instances. [mDNS, RFC 6762](https://www.rfc-editor.org/rfc/rfc6762.html) supports DNS on a local link. | A service announcement is neither authentication nor approval to send. |
| Peer networking | Compare [Android Wi-Fi Aware](https://developer.android.com/develop/connectivity/wifi/wifi-aware) with [Apple Wi-Fi Aware](https://developer.apple.com/documentation/wifiaware/connecting-paired-devices). Record discovery, pairing and data-path establishment separately. | A working NAN data path is not an AirDrop target or an application protocol. |
| File exchange | Verify the receiver, approve the selected file, complete the transfer and compare the received bytes. | A matching file alone does not prove peer authentication, encryption or offline operation. |

The standards above are candidates for independent implementations, **not a description of the internal stack of every vendor product**. The [first case study](pixel-8-pro.md) looks at AWDL and Google Wonder separately from Wi-Fi Aware.

## Reproducible two-way test

1. Use two consenting devices. Choose a small, non-sensitive text file and send it as a file, not as converted media. Record its byte count and calculate SHA-256 locally where possible.
2. Record **A → B**: sending app or system menu, receiving UI, visibility, whether the intended peer appeared, which approval was required and whether the file arrived. Mark hidden protocol stages as unknown.
3. Compare the received file with the original. If you cannot verify the bytes, report “received, integrity unchecked”. Do not claim a verified transfer based on the sender's success banner alone.
4. Repeat **B → A**. A success in one direction says nothing about the reverse. During a separate attempt, decline the transfer and check that nothing is saved.
5. If testing offline operation, repeat with internet access unavailable on **both** devices while preserving the required local radio or network. Record the change. An offline result alone does not distinguish a router from a direct link.

Example report format (illustrative, not a measurement):

| Direction | Entry point | Last confirmed step | First failure or unknown |
| --- | --- | --- | --- |
| A → B | System picker | Receiver accepted | No file saved |
| B → A | Companion app | File saved | Integrity unchecked |

For repeatable reports, use [Issues](https://github.com/skynes/NeronDrop/issues/new/choose). For hypotheses, unexplained differences or a new platform, start a [Discussion](https://github.com/skynes/NeronDrop/discussions).
