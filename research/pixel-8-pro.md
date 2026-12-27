# Pixel 8 Pro ↔ iPhone: what we found below the AirDrop share sheet

**NeronDrop research notes · NeronOS · 26–27 December 2026 · `husky` / BCM4398 D0**

[NeronDrop](../README.md) | [Russian summary](pixel-8-pro.ru.md) | [Diagnostic patch for review](../patches/nan-fwcap-dev11.patch)

Google [lists the Pixel 8a](https://www.android.com/quick-share/with-iphone/) for Quick Share interoperability with AirDrop, but not the Pixel 8 or 8 Pro. Could we get two-way sharing on a Pixel 8 Pro running our own Android build? We started with an iPhone, a Bluetooth counter and a Wi-Fi interface that claimed to support monitor mode. We ended up comparing three Linux drivers and nine revisions of Wi-Fi firmware.

**We did not get AirDrop working.** We did find a question that someone with a Pixel kernel build environment can help answer: **does BCM4398 D0 actually return bit 26 in its NAN capability reply?** The Android framework says no to pairing, but the driver does not pass that bit up. The firmware initializes it to zero, but that's not necessarily what it returns.

If you work on Broadcom DHD, Pixel kernels or Wi-Fi Aware, see **How to help** at the end. Even an independent build failure with the first relevant error would be useful.

## Three different meanings of “share with an iPhone”

| Goal | What the iPhone user would do | Where we got |
| --- | --- | --- |
| Native AirDrop interoperability | Use the system share sheet, no extra app | Observed BLE activity. No confirmed peer, Apple Wireless Direct Link (AWDL) session or file transfer. |
| Our own Wi-Fi Aware link | Pair and use a compatible iOS app | Android exposes Aware, not NAN pairing. This is the subject of the patch. |
| Local web transfer | Scan a QR code and use Safari | An untested app-only alternative, not AirDrop. |

The last two are **not** steps toward appearing in the AirDrop picker. In particular, the firmware bit discussed here is **not an AirDrop switch**.

Our phone ran NeronOS dev11 (Android 17, API 37), kernel `6.1.162-android14-11-g2728c769a566-ab16965227`, `bcmdhd4398` driver `103.101.26.48`, reported Wi-Fi firmware `24.100.671.86.2`. We did not find Google Play services or `com.google.android.mosey` in the package list. This is not a test of stock Google software. We checked live system state, then separately inspected matching build artifacts. A matching firmware version string is not a byte-for-byte readback from the chip.

## 1. A Bluetooth signal, then a misleading Wi-Fi interface

Our Android test app counted BLE observations matching Apple manufacturer ID `0x004c`, type `0x05`, length 18. We compared three manual runs with a nearby iPhone. These are counts of observations, not devices.

| iPhone scenario | First 10 s | Middle 30 s | Last 10 s |
| --- | ---: | ---: | ---: |
| Open the AirDrop sharing UI in the middle window | 82 | 500 | 34 |
| Bluetooth off in Settings | 0 | 0 | 0 |
| Bluetooth on, stay on the home screen | 0 | 0 | 0 |

The rate went from 8.2 to 16.7 observations per second in the positive run. The nonzero counts on both sides of the window matter: we can't reliably time the UI, identify a sender or claim peer discovery from this one run.

`iw phy phy0 info` advertised monitor mode, consistent with the driver's `0x74e` interface mask. But monitor was absent from the advertised concurrent interface combinations. Our temporary `ndmon0` reported **monitor** in `iw`, **Ethernet** (type 1) in sysfs and zero RX in the sampled interval. We checked counters, not packet contents.

There was a catch: the interface was on channel 161 (5805 MHz). We later located our iPhone hotspot on channel 44 (5220 MHz). Selecting 44 returned `EBUSY`, even without an association. With `wlan0` down, bringing `wlan1` down removed `ndmon0`; creating it again in that state returned `ENODEV`. The driver's [shutdown](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/dhd_linux.c#L7554) and [virtual-interface cleanup](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/wl_cfgvif.c#L1605) are consistent with this, not a trace of the event. **We never established a same-channel RX control.** A hotspot was a known signal source, not an AWDL test.

We also checked the compiled module's `netdev_monitor_ops` using kernel type information (BTF) and ELF relocations. On a **different** radiotap path (type 803), [dhd_monitor_start](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/dhd_linux.c#L5420) frees the outgoing packet and returns success. That explains why success on that transmit path would be misleading. It does **not** explain `ndmon0` receive counters.

## 2. Why not just enable Google Wonder?

The four base Zuma device trees in our build contain an enabled Wonder node and provider reference. **All eight Husky overlays explicitly disable it.** We found no standalone Wonder module in the build. More importantly, [Wonder](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/wonder/main.c#L79) expects a compatible provider. BCM4390 has [provider operations](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4390/dhd_custom_google.c#L2190) and a [dedicated DHD_ART path](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4390/dhd_linux.c#L6053). We did not find their equivalent in the corresponding BCM4398 sources.

As a cross-check we counted distinct firmware map names with a standalone `ART` token, not substrings like `start`. All nine Husky D0 maps scored zero. In nine Komodo B1 maps the first six scored zero, then 29, 34 and 36. Sample Akita and Tegu A3 maps each scored 34. The [Pixel 8a kernel build](https://android.googlesource.com/kernel/devices/google/akita/+/a2c93de29369026236788404d70417fbd666ce8c/BUILD.bazel) uses BCM4383, not BCM4398.

Symbol names are clues, not radio tests. This is neither proof that the silicon cannot do AWDL nor a claim about the exact implementation of Google's product. We would revisit this route with a documented BCM4398 provider or a matching driver/firmware example, not just an overlay edit.

## 3. Wi-Fi Aware is available. Pairing is a separate capability.

For an **app-to-app** alternative, we looked at Wi-Fi Aware (Neighbor Awareness Networking, NAN). Here are the relevant values from `dumpsys wifiaware` on the phone:

```text
mUsageEnabled=true
maxNdiInterfaces=1
maxNdpSessions=8
supportedCipherSuites=1
isNanPairingSupported=false
supportedPairingCipherSuites=0
```

The [Android API](https://developer.android.com/reference/android/net/wifi/aware/Characteristics) distinguishes data-path ciphers from pairing ciphers. Eight possible data paths do not imply eight paired peers. [Apple's app API](https://developer.apple.com/documentation/wifiaware/connecting-paired-devices) works with paired devices. Even if we get pairing, we still need compatible discovery, a data path and an application protocol on both sides.

For a future controlled experiment, the [AOSP test app](https://android.googlesource.com/platform/packages/modules/Wifi/+/refs/heads/android17-qpr2-release/tests/WifiAwareTestApp/) and [Apple sample](https://developer.apple.com/documentation/wifiaware/building-peer-to-peer-apps) share the service name `_sat-simulation._udp`. Matching the name doesn't make the transports compatible. Test pairing and subsequent verification separately from sending data.

Which component says “no”? We checked the installed Wi-Fi service's DEX, not just the latest AOSP tree. Like [Android 17](https://android.googlesource.com/platform/packages/modules/Wifi/+/refs/heads/android17-release/service/java/com/android/server/wifi/aware/WifiAwareNativeManager.java#161), it requires both Mainline supplicant availability and the PC feature to select that path. `config_wifiMainlineSupplicantEnabled` and the PC feature were both false. That leaves the vendor HAL path.

[QPR2](https://android.googlesource.com/platform/packages/modules/Wifi/+/refs/heads/android17-qpr2-release/service/java/com/android/server/wifi/aware/WifiAwareNativeManager.java#198) adds `config_wifiAwareUseSupplicant` as an alternative to the PC condition. But a setting cannot supply missing driver operations. In the archived dev11 `wl_cfg80211_ops`, `start_nan`, `stop_nan`, `add_nan_func`, `del_nan_func` and `nan_change_conf` were zero with no relocations; control entries for scanning and remain-on-channel resolved normally. `iw` showed `aware_nmi0` as managed, not a NAN interface. This fits vendor offload, not an absence of Aware. See [Android's Aware architecture](https://source.android.com/docs/core/connect/wifi-aware-architecture.pdf).

## 4. Three drivers, two incompatible meanings of the same byte

We compared all three source trees at the **same** [LineageOS revision](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/tree/25a95e4a29816368c4877c42d7c6865a75236164/wlan). The last column is from separate static firmware samples, **not** live results on three phones.

| Driver capability handler | Passes pairing bit to HAL? | Pairing / bootstrapping vendor commands `0x1715–0x1719` | Initial firmware word, before chip ROM |
| --- | --- | --- | --- |
| [BCM4398](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/wl_cfgnan.c#L6886) · Husky D0 | No | Absent | `0x49c8035f` · clear · `24.100.671.86.2` |
| [BCM4390](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4390/wl_cfgnan.c#L8755) · Komodo B1 | Yes | Present | `0x4dc8035f` · set · `27.10.1121.57.31` |
| [BCM4383](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4383/wl_cfgnan.c#L8758) · Akita / Tegu A3 | Yes | Present | `0x0848035f` · clear · `20.25.929.120` |

BCM4398 [defines the pairing bit](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/include/wlioctl.h#L17382). But `wl_cfgnan_get_capability` clears the output and never sets `is_pairing_supported`. This alone can explain a negative report **even if the firmware returns a positive one**. Meanwhile, static inspection of our `libwifi-hal.so` found code constructing all five commands and event registrations for 50, 51, 53 and 54. We couldn't confirm a separate registration for 52. Code in the HAL is not a successful exchange.

Why not copy the other drivers? Two examples from the firmware interface:

- The V1 capability structure is 40 bytes in all three. `flags1` starts at offset 0 and the first cipher mask at 36. Byte 37 is [padding on BCM4398](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/include/wlioctl.h#L17413), but a second mask on BCM4383/4390. Treating padding as capability data could invent support.
- The fixed part of `wl_nan_pairing_oper_t` is 20 bytes. Bytes 17–19 are reserved on BCM4398, but carry a response code and a 16-bit pairing ID on the other two. The 4398 headers also lack the separate end command `0x1004` and XTLVs `0x1007–0x100d`. Even the two reference drivers differ in local/remote ID ordering during bootstrapping.

Matching lengths are not evidence of a matching ABI. A real port would touch at least `wl_cfgvendor.c/.h`, `wl_cfgnan.c/.h` and `include/nan.h`, plus the firmware interface. We stopped before that work.

## 5. Nine firmware snapshots: one bit changed in the initializer

We paired binaries and symbol maps from the same revisions in the [unofficial Husky D0 history](https://github.com/TheMuppets/proprietary_vendor_google_husky/commits/lineage-24.0/proprietary/vendor/firmware/fw_bcmdhd.map_4398_d0). This is a sample, not every Google release. All nine maps contain **46 distinct `nan_pairing$` names**. Looking at names alone, nothing appeared to change.

We used `_ftext` and `nan_cmn$_nan_cmd_get_fw_cap` to locate the capability getter and compared its Thumb disassembly using Capstone. The code clears 40 bytes, writes an initial flags word, sets byte 36 to `0x11`, calls `nan_disc_get_fw_capab` with a pointer to the structure, then packs the result as XTLV `0x0801`.

| Samples | Initial `flags1` | Bit 26 |
| --- | --- | --- |
| Seven from `AP3A.241005.015` through `BP4A.251205.006` | `0x4dc8035f` | 1 |
| `CP2A.260605.012` and `CP3A.260905.009` | `0x49c8035f` | 0 |

`0x4dc8035f XOR 0x49c8035f = 0x04000000` — exactly `WL_NAN_FW_CAP_FLAG1_PAIRING`. For a cross-check, we compared the 216-byte span up to the next symbol. Excluding the final literal word and normalizing five branch-with-link instructions after matching call targets by name left 212 identical bytes in all nine samples and our archive. This is a comparison of **one getter**, not of entire firmware images.

For reproduction, the Husky repository commit prefixes in chronological order are `71369ed544aa`, `daa79e39ff03`, `2432a657010f`, `e805b7e2811c`, `647adf555232`, `d8c7bec9fe20`, `c6b5dae7ce06`, `ebf92fcfc3d1`, `2897b254e14a`. The SHA-256 of the normalized 212 bytes (each of the five 4-byte BL instructions replaced with zeros) was `caa28e409495c8d79a28a49b9e8f31999cbc90ebf63b2abf268f2c0e2b18d370`.

The critical unknown is the call into **Wi-Fi chip ROM**, not the Android ROM. Its body isn't present in the binary we examined. It can modify that structure before the reply is sent. We don't know the returned bit, whether the older versions ever supported working pairing, or why the initializer changed. **This is not a reason to downgrade firmware.**

## 6. The smallest measurement that would change our next step

The [diagnostic patch](../patches/nan-fwcap-dev11.patch) observes an existing `nan` GET in [dhd_msgbuf_wait_ioctl_cmplt](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/dhd_msgbuf.c#L11921). Here the response length is still available and the request hasn't been overwritten. Later the length is clamped and the [status handler](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/wl_cfgnan.c#L1868) changes the count. The patch is intended to send no new requests and change no capability fields.

It accepts a single-command batch (`0x8000`), successful transport and command status, a bounded 56-byte response, command `0x0802` of length 48 and V1 XTLV `0x0801` of length 40. It reports only the bit and the first mask byte, or an unknown length, once per log site. **Expected interpretations, not device logs:**

| Observation | What we would do |
| --- | --- |
| `NeronDrop FW_CAP v1 pairing=1 mask0=…` | Review the exact command/event ABI, IDs and failure handling before considering a port. Not proof of working pairing. |
| `NeronDrop FW_CAP v1 pairing=0 mask0=…` | This reply did not advertise pairing. Stop the port for this combination unless new evidence appears. |
| `unknown len=…`, a cached result, another format or no line | Inconclusive. Check the observation point and layout. Never convert silence into zero. |

**Validation so far:** the patch applied and reversed on the pinned files. An isolated helper with transport and logging stubs passed 401 synthetic cases under each of Clang and GCC; Clang also produced an AArch64 relocatable object for the helper. **We have not compiled the patched driver, loaded it, or measured the reply.** The tests do not establish kernel integration or runtime safety.

## How to help

Please [share a result](https://github.com/skynes/NeronDrop/issues/new/choose) or [join the discussion](https://github.com/skynes/NeronDrop/discussions) in English or Russian. Three especially useful contributions:

1. **Pixel kernel builders:** can you reproduce the unmodified `shusky` module build, then build the diagnostic variant? A public manifest reference, exact toolchain, commands and first sanitized error or ABI comparison are more useful than a binary.
2. **DHD / firmware maintainers:** is there a documented way to observe the final V1 reply on 4398 D0? Are the length, status checks and hook placement correct? Is there a public specification for byte 37 or the pairing event layout on this revision?
3. **Wi-Fi Aware or Wonder contributors:** do you have a documented BCM4398 provider, or a reproducible app-to-app pairing result? Please distinguish discovery, pairing, data path, file transfer and native AirDrop.

### Build-only starting point

These are **proposed** commands for an already prepared, matching Linux Kleaf workspace, not a standalone build recipe. The [module target](https://github.com/LineageOS/android_kernel_google_gs-6.1_google-modules/blob/25a95e4a29816368c4877c42d7c6865a75236164/wlan/bcm4398/BUILD.bazel#L5) appeared in our original distribution build. See the [shusky configuration](https://github.com/LineageOS/android_kernel_google_gs-6.1_devices/blob/ba698eb0f2346c989675398171b045d486534f60/google/shusky/device.bazelrc). Key revisions, not a complete manifest:

```text
private/google-modules  LineageOS/android_kernel_google_gs-6.1_google-modules  25a95e4a29816368c4877c42d7c6865a75236164
private/devices         LineageOS/android_kernel_google_gs-6.1_devices         ba698eb0f2346c989675398171b045d486534f60
common/gki              AOSP kernel/common                                    2728c769a566e796c292c20ed761fd168cc176dc
build/kernel            AOSP kernel/build                                     c775d0ed395949beb73d48ade80ae4df6606b7d4
```

From the kernel workspace root, first try the clean baseline and preserve the result:

```sh
tools/bazel cquery --config=shusky //private/google-modules/wlan/bcm4398:bcmdhd4398 --output=files
tools/bazel build --config=shusky //private/google-modules/wlan/bcm4398:bcmdhd4398
```

In a separate clean copy, place the raw patch at the workspace root, review it, then try:

```sh
git -C private/google-modules apply --check --whitespace=error ../../nan-fwcap-dev11.patch
git -C private/google-modules apply ../../nan-fwcap-dev11.patch
tools/bazel build --config=shusky //private/google-modules/wlan/bcm4398:bcmdhd4398
```

Compare like-for-like outputs at the same packaging stage: `vermagic`, dependencies, symbol CRCs, `__versions` (353 entries in our reference module) and new imports. This is a build/review request, **not** an installation procedure. Please do not load third-party modules, swap firmware between chips or disable kernel protections.

### Reference SHA-256 values

```text
1e23308bae4dcd323c14926a5ed9dd6ea9c41e23dd59b819184e4093bbf9a718  fw_bcmdhd.bin_4398_d0
7bab27f8918bdb78ff99766094484dd0cf1e05bf08b7405c8ad51254e539fe7c  fw_bcmdhd.map_4398_d0
e1d67959d9c062e77e99dceb1b58cb196d120fe438140a50ef1337ea42acb75c  bcmdhd4398.ko (dev11, unmodified)
8d69a1d643b48e7b5fa827de2f8389c776df6db8e811c5d5cd157c23460b2f25  service-wifi.jar
5e148f1b46707c6fb195ebc6d73d0f96bb76c5d932edce5e0b622606b1989cbb  nan-fwcap-dev11.patch
```

Please share **source references and minimal results**, not full logs, device identifiers, network names, captures, keys, firmware images or prebuilt modules.

### The practical fallback

If the goal is simply moving a file both ways without an iOS app, we could test a short-lived local session on a trusted LAN, then a [Pixel local-only hotspot](https://developer.android.com/develop/connectivity/wifi/localonlyhotspot). Safari opens a one-use QR link; the Pixel owner explicitly approves the selected files. A first test would round-trip a harmless file offline, compare its SHA-256 and reject reuse of the link. Real files need authenticated encryption, size limits and automatic expiry. This would be independent of [Google's internet-based QR fallback](https://support.google.com/android/answer/9286773?hl=en). We haven't built or tested it.

For now we're pausing here. One trustworthy capability reply would tell us more about the app-to-app route than another round of toggling Android flags.
