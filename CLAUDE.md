# NewCherry38/bitchord — personal fork of BitChord

Personal build of BitChord (upstream: github.com/kushagrasinghx/BitChord, GPL-3.0) for one
user, Halil. He writes in casual Turkish ("kanka", "aga") and wants direct, technically dense
answers. Reply in Turkish.

## Why this fork exists

1. **FiiO JM21 DAP fix ("wired").** The JM21 reports its headphone output as
   `TYPE_BUILTIN_SPEAKER` and does not advertise `ENCODING_PCM_FLOAT`. Upstream therefore
   classifies it as the phone speaker (`Route: PHONE`), caps output at 16-bit, and the FLAC
   decoder truncates 24-bit files to 16-bit. The fork treats any route on a hi-fi DAP as WIRED
   and allows Float32.
2. **Pixel Watch 4 → phone → JM21 remote control** over the phone's hotspot (`HotspotLink`).
3. **Personal GitHub Actions build** (`.github/workflows/personal.yml`).

## Where the patches live (keep them when merging upstream)

- `app/.../playback/AudioRouting.kt`
  - `isHifiDap`: checks MANUFACTURER/BRAND/MODEL/PRODUCT/DEVICE for fiio, jadeaudio, hiby,
    shanling, ibasso, cayin, astell, iriver, questyle, or Sony `nw-*`. (JM21: Build.MODEL is
    "FiiO JM21".)
  - `kindOf`: `TYPE_BUILTIN_SPEAKER -> if (isHifiDap) WIRED else PHONE`.
- `app/.../playback/PlaybackService.kt`
  - `resolveActiveRouteKind`: on a DAP, a null device, unknown type or PHONE falls back to WIRED.
  - `shouldEnableFloatOutput`: `advertisesFloat` is also true for `WIRED && isHifiDap`.
- `app/.../playback/audio/OutputNegotiator.kt`: same `advertisesFloat` OR-condition.
- `app/.../playback/AudioOutputStatus.kt`: route mapping has `isHifiDap -> WIRED` before the
  PHONE fallback.
- `app/.../data/AppUpdateChecker.kt`: polls **this fork's** releases, never upstream. An
  upstream APK (different key, no patches) once replaced the personal build on the JM21 and
  brought back the 16-bit cap.
- `app/.../wear/HotspotLink.kt` (new), `wear/WearBridge.kt`, `BitChordApplication.kt`
  (`HotspotLink.start`), `tv/.../wear/HotspotLink.kt` (no-op stub).
  - The DAP is the player and a TCP client. The phone is the controller and a TCP server on
    port 47123.
  - The player finds the phone through the default gateway.
  - The protocol is newline-JSON (hello/welcome/cmd/state/queue/ping), authenticated with
    `BuildConfig.HOTSPOT_LINK_TOKEN`.
  - `WearCommandService` calls `HotspotLink.forward()` first.
- `app/build.gradle.kts`, `tv/build.gradle.kts`: `HOTSPOT_LINK_TOKEN` BuildConfig field, read
  from local.properties or env. TV gets an empty value.

## Build and install

- Pushing to `main` triggers "Personal build". It builds `:app:assembleDevRelease` and
  `:wearos:assembleDevRelease` and produces two artifacts: `bitchord-phone-and-dap` and
  `bitchord-watch`. A run takes about 15 minutes.
- No secrets are set, so **every run generates a new signing key and hotspot token**.
  Consequences:
  - Uninstall BitChord from the phone, JM21 and watch, then install all three from the
    **same run**.
  - Wearable Data Layer needs the same package and key on phone and watch.
  - The watch is installed over ADB.
  - On the JM21, the arm64-v8a APK once failed to install; use the other APK.
- For in-place updates, add the repo secrets `PERSONAL_KEYSTORE_B64`,
  `PERSONAL_STORE_PASSWORD` and `HOTSPOT_LINK_TOKEN`. The session proxy cannot set secrets;
  the user must add them in the GitHub UI.
- Never commit keystores or tokens.
- For docs-only commits, add `[skip ci]` to the message.

## Merging upstream

```
git remote add upstream https://github.com/kushagrasinghx/bitchord
git fetch --depth=200 upstream main
git merge upstream/main
```

The 1.10 merge (Nov 2026) was conflict-free. After a merge:
- grep for `isHifiDap`, `HotspotLink` and `LATEST_RELEASE_URL` to confirm the patches survived;
- grep for any new `Kind.PHONE` caps that bypass `isHifiDap`.

## Devices and verified state (Dec 2026)

- **FiiO JM21**, 4 GB RAM, rooted as of Dec 2026.
  - FiiO DAPS gives system-wide bit-perfect output; the status bar shows the real rate.
  - The BitChord Audio Pipeline should show `Route: WIRED` and a Float32 decoder with no
    resampling. Its "System: AudioFlinger Mixer 48 kHz" label is generic and ignores DAPS.
  - BitChord settings on the JM21:
    - Bit-perfect mode off; no Direct USB or AAudio needed.
    - Loudness normalization off. A fresh install turns it back on; the Gain line must read
      empty or 0 dB.
    - EQ Flat.
  - A 2026-11 firmware added background optimization. Exempt BitChord from it so HotspotLink
    is not killed.
- **OnePlus 15** (CPH2747, SM8850): stock ColorOS 17.0.0.102, SukiSU root, STRONG Play
  Integrity via TrickyStore hack mode + TEESimulator.
  - With the FiiO KA15 USB DAC, **Direct USB mode works on stock**: 16/44.1 FLAC goes
    bit-perfect at PCM24/44.1.
  - The earlier screen-off freeze and the "audio dies after unplugging the DAC" bug were
    caused by the custom ROM (Infinity X). Fork workarounds for them (root audioserver
    restart, USB-disconnect tricks) are not needed and were reverted.
  - The Oplus bit-perfect mixer path (MIXER_BEHAVIOR_BIT_PERFECT) is broken: the stream
    opens but gets no initial volume, so it plays silent.
- **Pixel Watch 4**: controls the JM21 through the phone hotspot.
- Earphones: Simgot ET142, FiiO FD15 (4.4 mm balanced preferred).

## Do not

- Re-add root `setprop ctl.restart audioserver` on DAC detach. It caused a lock-screen freeze.
- Point the update checker back at upstream.
- Give the user phone-flashing advice casually. The OnePlus 15 has hardware anti-rollback;
  old Canoe/efisp leftovers sit in `persist`; never relock the bootloader. Use only full OTA
  packages installed twice via local install; incremental OTAs caused an eSE/PIN failure.
