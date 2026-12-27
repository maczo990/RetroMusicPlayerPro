# Direct DAC device matrix — the driver database (single source of truth)

> **What this file is.** The per-device record of every Direct-DAC output we have built: which
> driver runs on which machine, whether AudioFlinger bypass was *measured* or only claimed, which
> sample rates the HAL really accepted, and what depth reaches the DAC. `app/src/main/assets/dac_drivers.json`
> is the runtime copy of this knowledge (the app reads it); **this file is the human-readable master**
> and the place where a new device gets its row *before* the JSON entry is written.
>
> Rules of the database (same discipline as `docs/direct-dac-driver-plan.md`):
> 1. A number enters the matrix only from a **measurement on that machine** (probe, logcat line, HAL dump).
>    Marketing specs ("S-Master HX does 705.6 kHz") never enter.
> 2. `status: ACTIVE` requires measured rates; `EXPERIMENTAL` = works partially or unverified route;
>    `PLANNED` = no driver yet; `NONE` = fallback profile.
> 3. If we do not know a vendor route key, the row says *empty* — never a guessed `setParameters()` call.

Related docs: [direct-dac-driver-plan.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/direct-dac-driver-plan.md)
(phases and decisions), [device-info-checklist.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-info-checklist.md)
(what to dump with adb), [driver-format-matrix.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/driver-format-matrix.md)
(which output plays which format), [audio-direct-dac-bitperfect.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/audio-direct-dac-bitperfect.md).

---

## 1. Master matrix (all devices we know)

| Device | Android / API | Profile id (`dac_drivers.json`) | Driver class | Output path | AudioFlinger bypass **measured?** | Verified DIRECT rates (16-bit) | Real 24-bit at the DAC? | Volume strategy | Vendor route keys | USB host | Root | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Sony NW-ZX2** (ICX1265) | 4.2.2 / 17 | `sony_nw_zx2` | [`Zx2Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/Zx2Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`, legacy 7-arg ctor | **YES** — `AudioTrack DIRECT ok (rate=44100 ch=2 enc=2)`, consumption ~90 kB / 2 s, no underrun with buffer = min×2 | 44100, 48000 Hz | **NO** — framework 4.2.2 has only `PCM_16BIT`/`PCM_8BIT`; 24-bit files stay in the DIRECT pipe and are flattened TPDF → 16 | `mirror_software` (gain mirror; 100 % at max level = untouched PCM) | empty (`change_dac_route`, `highres` are candidates, unconfirmed) | no | no | **EXPERIMENTAL** |
| **Astell&Kern SA700** (AK200) | 5.1.1 / 22 | `ak_sa700` | [`AkSa700Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/AkSa700Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT` | **YES** — probe accepted DIRECT at all six rates; FLAC 24-bit files played through DIRECT by ear, no "sh sh sh" | 44100, 48000, 88200, 96000, 176400, 192000 Hz | **YES (measured 2026-12-17)** — `enc=21` (`ENCODING_PCM_8_24BIT`, aligned-32) played through DIRECT at 48 kHz: `AudioTrack DIRECT ok (rate=48000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=65536 B (min=32768, x2)`; the DAC LED changed colour between a 16-bit and a 24-bit file. `enc24Verified = 21`, `rates24Verified = [48000]` — other rates still need an ear pass before they are written into the base | `system` (hardware volume works; do not double-attenuate) | empty (`change_dac_route` probe did not answer) | unknown | no | **ACTIVE** (16-bit bypass at all measured rates) |
| **Astell&Kern SE100** | 6.0.1 / 23 | `ak_se100` | [`AkSe100Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/AkSe100Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`; ALSA card `avl7420-AK8157`, pcm device `ak8157-spdif-0` | **YES** — measured 2026-12-15: DIRECT accepted in all eight rates, `AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=38400 B (min=8224, x2)` | 44100, 48000, 88200, 96000, 176400, 192000, **352800, 384000** Hz (measured) | **YES (measured 2026-12-17)** — this ROM defines its own `AudioFormat` fields (`ENCODING_PCM_32BIT = 20`, `ENCODING_PCM_8_24BIT = 21`) and the probe reports `enc=21 … rates=[44100 … 384000] uzywalne=21`. A 24-bit file really played at 96 kHz: `AudioTrack DIRECT ok (rate=96000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=76800 B (min=16448, x2)` — exactly 2× the s16 `min`, which is what a 4-byte frame means. LED colour changed between 16-bit and 24-bit files. `enc24Verified = 21`, `rates24Verified = [96000]`. `audio_policy.conf` also lists `DSD_NATIVE_BIT` / `DSD_DOP_BIT` | `system` (A&K hardware volume; ear check inside DIRECT still pending) | empty — route probe answered nothing | unknown | no | **ACTIVE** (16-bit bypass at all eight rates **and** 24-bit `enc=21` heard on this unit) |
| **FiiO M15** (Exynos 7872 / `maestro7872`) | 7.0 / 24 | `fiio_m15` (added after reading the device) | [`FiioM15Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/FiioM15Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`; HAL blob `audio.primary.maestro7872.so` | **YES** — measured 2026-12-15: DIRECT accepted in all eight rates, `AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=61568 B (min=30784, x2)` while playing a 24-bit/96 kHz FLAC with no resample | 44100, 48000, 88200, 96000, 176400, 192000, **352800, 384000** Hz (measured) | **NO — HAL capable, container wrong**: FiiO's ROM adds `ENCODING_PCM_32BIT = 22` (absent from AOSP) and accepts it with DIRECT in every rate; `audio_policy_configuration.xml` declares `PCM_24_BIT` / `PCM_8_24_BIT`. The field name says the container is **s32_le (4 B)**, so the probe measures it and refuses to feed it 3-byte samples | `system` (ear check inside DIRECT pending) | empty — no vendor key known; HAL strings show none reachable | unknown | no | **EXPERIMENTAL** (bypass measured at every rate; depth needs a 4-byte container writer) |
| **Sony NW-ZX507 / NW-ZX500 series** | 9 / 28 | `sony_nw_zx500` (added after reading the device) | [`SonyZx500Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/SonyZx500Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`; AAudio EXCLUSIVE stays a user opt-in | **YES** — `AudioTrack DIRECT ok (rate=88200 ch=2 enc=2)` while playing `Snowflake.flac` (24-bit/88.2 kHz), no resample, no underrun; probe initialized DIRECT in all six rates | 44100, 48000, 88200, 96000, 176400, 192000 Hz (measured) | **NO** — this ROM's `AudioFormat` has no deep PCM field at all, and the blind probe (`enc=21`, `enc=22`) got `getMinBufferSize = -2`. The HAL's own XML promises `PCM_32_BIT`, but AudioTrack cannot ask for it. AAudio: `-883` on packed + EXCLUSIVE→SHARED → TPDF → 16 | `mirror_software` (measured: `setVolumeMirror: lustrzany poziom strumienia`) | empty — probe answered nothing; Sony's own keys are in the HAL blob, not public | unknown | no | **EXPERIMENTAL** (bypass measured at every rate; depth is the only open item) |
| **Sony NW-WM1AM2** (CXD3704SER / icx1298) | 11 / 30 | `sony_wm1am2` (dodany 2026-12-19 po odczycie i pomiarze) | [`SonyWm1Am2Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/SonyWm1Am2Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`; AAudio EXCLUSIVE zostaje osobnym wyborem | **YES** — log `profile: id=sony_wm1am2`, brama `driver=SonyWm1Am2Driver supports=true`; 44.1/96/192 kHz z `outRate` = żądane, `realtimeRatio` 1,03–1,04, zero backpressure | 44100, 48000, 88200, 96000, 176400, 192000 Hz (zmierzone). **352.8 i 384 kHz są POZA drabiną**: track z `FLAG_DIRECT` się inicjalizuje, ale `getSampleRate()` zwraca 192000 — framework resampluje | **NO** — ROM nie ma pola `AudioFormat` głębszego niż 16 bit; harness z wymuszonym numerem: enc=20 HAL odmawia wyjścia DIRECT, enc=21/22 framework odrzuca (`-2`), float (`enc=4`) inicjalizuje się, ale `write()` = `-3`. `enc24Verified = 0` | `mirror_software` (przejęte z ZX507; do potwierdzenia odsłuchem) | empty — Sony nie odpowiada odczytem zwrotnym; „Hi-Res Streaming" jest przełącznikiem użytkownika w ustawieniach systemowych | unknown (brak roota, `/proc/asound` zablokowany) | no | **ACTIVE** (drabina 16-bit zmierzona na urządzeniu; głębokość i odsłuch otwarte) |
| **Astell&Kern KANN ALPHA** (RK3326 / AK Hi-Fi Audio) | 9 / 28 | `ak_kann_alpha` (added after reading the device) | [`KannAlphaDriver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/KannAlphaDriver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT` z kodowaniem zapisanym w bazie (`enc24Verified = 21`, ramka aligned32) — ta sama rura co SE100 / SP1000M | **YES** — in-app probe ("DAC w tym urządzeniu") reported `direct16=[44100, 48000, 88200, 96000, 176400, 192000]`, `mikser=48000 Hz` | 44100, 48000, 88200, 96000, 176400, 192000 Hz (measured) | **YES (measured 2026-12-18)** — `sonda HAL-a: kodowanie 21 (0x15, 24-bit, aligned32 (8_24, 4 B)) przyjete w 96000 Hz z FLAG_DIRECT` oraz `AudioTrack DIRECT ok (rate=96000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=131136 B (min=65568, x2)`; dioda DAC-a zmieniła kolor między plikiem 16-bit a 24-bit. Wcześniejszy odczyt `direct24=[]` z 2026-12-14 pochodził od sondy, która nie pytała o kodowania po numerze. `enc24Verified = 21`, `rates24Verified = [96000]`; AAudio refused packed (`-883 = AAUDIO_ERROR_INVALID_FORMAT`) and degraded EXCLUSIVE → SHARED. (Measured before Faza H: the ladder now also asks for packed in the *other* sharing mode, so this row has to be re-measured.) Vendor path is their own (`ro.boot.audio.max.bitssample=32`, `iriver.usbaudio.mode=dop`) | `system` (A&K hardware volume works — do not mirror) | empty — `change_dac_route`, `dac_route`, `direct_dac`, `highres`, `hi_res`, `icx_audio`, `output_device` all unanswered; `usb_dac` (from HAL strings) still untested | unknown | no | **ACTIVE** (bypass w sześciu ratach + prawdziwe 24 bity `enc=21` w 96 kHz potwierdzone diodą; pozostałe raty 24-bit bez odsłuchu) |
| **Astell&Kern SP1000 / SP1000M** | 6.0.1 / 23 | `ak_sp1000m` (added after reading the device) | `AkSp1000Driver` | AudioTrack DIRECT; HAL accepts `enc=21` (aligned-32) **and** `enc=20` (`s32_le`) in all eight rates | **yes**, 96 kHz: `AudioTrack DIRECT ok … enc=2`, `min=8224` | 44100…384000 (probe, §4.7) | **YES (measured 2026-12-17)** — `AudioTrack DIRECT ok (rate=48000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=71456 B (min=35728, x2)`; LED colour changed between 16-bit and 24-bit files. `enc24Verified = 21`, `rates24Verified = [48000]` | unknown | none answered | unknown | no | **ACTIVE** (bypass + 24-bit `enc=21` confirmed on the unit; high-rate 24-bit still unlistened) |
| **Cayin N6Mk2** | 8.1 / 27 | `cayin_n6mk2` (added after reading the device) | [`CayinN6Mk2Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/CayinN6Mk2Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT` (`direct_pcm`); **float32 (enc=4) at native rate** for 48/88.2/96/176.4/192 kHz, PCM 16-bit DIRECT at 44.1 kHz | **YES** — production ladder 2026-12-23: `direct=true`, `outRate == rate`, ratio 0.95–1.00, zero errors; flinger mid-segment: `AudioOut_32D`, type 1 (DIRECT), `HAL format: 0x5 (PCM_FLOAT)` at 96 kHz | 44100, 48000, 88200, 96000, 176400, 192000 Hz (16-bit) / 48000, 88200, 96000, 176400, 192000 Hz (float32, `flatten16=false`) | **Integer 24-bit: NO** — SDK 27 has no deep integer field; forced 20/21/22 → `getMinBufferSize = -2`, constructor `Invalid encoding`. **Float32: YES** — mantissa holds all 24 bits exactly (`PcmFloat`, scale 1/2²³), so 24-bit files reach the DAC without TPDF at five rates; 44.1 kHz falls back to 16-bit + TPDF (HAL builds no DIRECT float there) | `system` (unverified by ear in DIRECT) | none answered | unknown | no | **EXPERIMENTAL** (float32 direct measured in five rates; integer 24-bit unreachable; ear check pending) |
| **Astell&Kern CA1000** | 9 / 28 (reported by the owner, not read by us yet) | `ak_ca1000` (hints taken from the product label; must be replaced with `getprop` values) | [`AkCa1000Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/AkCa1000Driver.java) | AudioTrack DIRECT + deep encoding chosen by measurement | **not measured** — no dump, no probe run yet | none (empty on purpose) | `enc24Verified = 21` — zmierzone na tym egzemplarzu 2026-12-18 (`sonda HAL-a: kodowanie 21 (0x15, 24-bit, aligned32 (8_24, 4 B)) przyjete w 96000 Hz z FLAG_DIRECT`, `AudioTrack DIRECT ok (rate=96000 ch=2 enc=21 …)`); drabiny rat nadal puste | `system` (A&K hardware volume; behaviour inside DIRECT unverified) | none | unknown | no | **EXPERIMENTAL — sonda HAL-a wykonana na urządzeniu; drabina rat i odsłuch pliku 24-bit przed nami** |
| **Astell&Kern SE200** (Exynos 7420, AKM AK4499) | 6.0.1 / 23 | `ak_se200` (dopisany po odczycie i pomiarze) | [`AkSe200Driver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/AkSe200Driver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`; karta ALSA `AK4499Single`, pcm `ak8157-spdif-0` (AKM AK4499 przez AK8157 po SPDIF — jedyny DAC z nazwą widoczną bez roota) | **YES** — zmierzone 2026-12-18 harnessem `DacProbeActivity`: `configured=true direct=true` w ośmiu ratach × {16, 24} bitów, `outRate == rate`, zero bledow zapisu; zrzut `media.audio_flinger` w srodku odcinka 96 kHz/24 bit: `Sample rate: 96000 Hz`, `HAL format: 0x4 (pcm8.24)`, tor klienta `Flags=0x001`, L/R dB = 0, `0 Effect Chains` | 44100, 48000, 88200, 96000, 176400, 192000, **352800, 384000** Hz (zmierzone, `enc=2`) | **YES (measured 2026-12-18)** — `enc=21` (`ENCODING_PCM_8_24BIT`, aligned32) przyjety z `FLAG_DIRECT` we WSZYSTKICH osmiu ratach, `outDepth=32`, `flatten=false`; okno 9 s daje realtimeRatio 0,99–1,01 takze w 352.8/384 kHz. **Uwaga:** na Androidzie 6 AudioFlinger nie tworzy osobnego watka direct — tor ląduje w watku miksera PRIMARY (`AudioOut_2`), wiec „ominięcie miksera” znaczy tu brak przetwarzania (unity gain, zero chainow efektowych), a nie osobny output thread | `system` (A&K hardware volume; zrzut flingera: 0 dB na torze DIRECT; odsłuch w DIRECT przed nami) | empty — `getParameters` nie odpowiedzial | unknown | no | **ACTIVE** (drabina 16 i 24 bitów zmierzona w osmiu ratach; brak tylko odsłuchu) |
| **Astell&Kern &amp;Futura SR25 MKII** (RK3326 / AK Hi-Fi Audio) | 9 / 28 | `ak_sr25_mkii` (dopisany po odczycie i pomiarze) | [`AkSr25MkIIDriver`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/AkSr25MkIIDriver.java) | AudioTrack + `AUDIO_OUTPUT_FLAG_DIRECT`, kodowanie z bazy (`enc24Verified = 21`, ramka aligned32); HAL deklaruje `PCM_8_24_BIT` i `PCM_32_BIT` w porcie primary az do 384 kHz | **YES** — harness `DacProbeActivity`: `configured=true direct=true` w ośmiu ratach × {16, 24}, zero bledow zapisu; zrzut `media.audio_flinger`: watek `AudioOut_D`, `Sample rate: 96000 Hz`, `HAL format: 0x4 (AUDIO_FORMAT_PCM_8_24_BIT)`, `Processing format: 0x4`, tor klienta `Flags 0x001` przy 96 kHz i 0 dB | 44100, 48000, 88200, 96000, 176400, 192000, **352800, 384000** Hz (zmierzone, `enc=2`) | **YES (measured 2026-12-18)** — `enc=21` przyjety z `FLAG_DIRECT` we WSZYSTKICH osmiu ratach (`outDepth=32`, `flatten=false`), bufor HAL-a rosnie do 713 440 B przy 384 kHz/24 bit; realtimeRatio ~1,0 w oknie 9 s (krótkie okna 0,83–0,92 = rozgrzewka HAL-a). Licznik underrunów staje na ~buforze startowym (4098 klatek) i nie rosnie | `system` (A&K hardware volume; odsłuch w DIRECT przed nami) | empty — `getParameters` nie odpowiedzial | unknown | no | **ACTIVE** (drabina 16 i 24 bitów zmierzona w osmiu ratach; brak tylko odsłuchu) |
| Any Android 9+ (no identity match) | ≥ 28 | `aaudio_exclusive_api28` | `AaudioExclusiveDriver` | AAudio EXCLUSIVE → SHARED fallback, else AudioTrack DIRECT | device-dependent, always reported honestly by the sink | probe-driven (`rateLadder == null`) | packed only if the HAL accepts it: the NDK header marks `PCM_I24_PACKED` and `PCM_I32` as "Available since API level 31", while the AAudio guide lists both formats with no version note — so on API 28 we still ask (the ladder does), but a success there is a vendor extension, not a documented guarantee | `mirror_software` | n/a | — | no | **EXPERIMENTAL** |
| Everything else | ≥ 16 | `generic_direct` | *(built-in: `DirectDacAudioBackend`)* | AudioTrack DIRECT best-effort | not claimed | probe-driven | ≤ 16 (or framework's own) | `system` | empty | — | no | **NONE** (default row, always last) |

Legend for "bypass measured": we accept it only with a logcat line proving the track/stream was
created in the file's native rate and consumed in real time (`SkyDirectDac: AudioTrack DIRECT ok …`,
`AAudio OK: … sharing=EXCLUSIVE`). For AAudio we additionally **read back** the stream state, so a
degradation to SHARED is written into the matrix instead of being hidden.

---

## 2. Driver ↔ profile consistency (checked automatically)

| Check | Owner test | Current result |
|---|---|---|
| Every `EXPERIMENTAL`/`ACTIVE` profile has a driver class in [`DriverRegistry`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/dac/DriverRegistry.java) or is deliberately built-in | `dac.DriverRegistryTest#everyUsableBundledProfileIsImplementedOrBuiltIn` | green |
| Every driver in the registry has a JSON row (no orphan drivers) | `dac.DriverRegistryTest#everyImplementedDriverHasAProfile` | green |
| ZX2 / SA700 / SE100 gates: SDK floor, identity hints, probe results | `dac.Zx2DriverTest`, `dac.AkDriversTest` | green |
| AAudio gate = API 28 **and** loaded `.so`; without it the profile degrades to generic 16-bit behaviour | `AaudioOutputGateTest`, `dac.DriverRegistryTest`, `audio.AaudioSharingModeTest` | green |
| Per-track sink choice never overwrites the user's output selection | `SinkPerTrackTest` (8 methods) | green |
| Depth negotiation + TPDF flattening + gain mirror | `audio.PcmDepthNegotiationTest`, `audio.PcmDitherTest`, `audio.PcmGainTest`, `audio.StreamVolumeMirrorTest` | green |

| Dwa nowe profile A&amp;K (`ak_se200`, `ak_sr25_mkii`) mają wpisy w bazie, sterowniki w rejestrze,
peine drabiny z pomiaru i **własny profil mimo wspólnego codename'u** (SE100/SE200 = `avl7420`;
SR25 MKII/KANN Alpha/CA1000 = `rk3326_mid`) | `dac.AkSe200AndSr25MkIIDriverTest` (11 metod) | green |

Full suite state after the 2026-12-18 session: **408 tests, 0 failures** (`./gradlew
:app:testDebugUnitTest --rerun-tasks`; 11 new tests in `dac.AkSe200AndSr25MkIIDriverTest` for the
SE200 / SR25 MKII profiles — measured ladders, profile ordering before `aaudio_exclusive_api28`, and
identity resolution on shared platform codenames), `app:assembleDebug` green.

---

## 3. Bit depth: what actually reaches each DAC today

| Device | Source can produce | Sink accepts | What the listener gets | Why |
|---|---|---|---|---|
| ZX2 (API 17) | Java FLAC → 24-bit packed LE; WAV → packed LE | only `ENCODING_PCM_16BIT` (`enc=2`) | 16-bit, TPDF dither + noise shaping | AOSP 4.2.2 `AudioFormat` knows **only** `PCM_16BIT=2`, `PCM_8BIT=3`; nothing else can be requested |
| SA700 (API 22) | same | only 16-bit (`enc24Verified = 0`) | 16-bit, TPDF | this ROM exposes no hidden 24-bit encoding; the old literal `0x1013` produced "sh sh sh" and was removed |
| SE100 (API 23) | same | HAL accepts `enc=21` (`ENCODING_PCM_8_24BIT`, aligned-32, 4 B) and `enc=20`; we build the track with `enc=21` and write that container through `PcmContainer` | deep path live at track level; **ear verdict pending**, so the quality claim stays 16-bit + TPDF | measured end to end 2026-12-15 (§9): `AudioTrack DIRECT ok (… enc=21, ramka aligned32 (8_24, 4 B))` |
| FiiO M15 (API 24) | same | HAL accepts `enc=22` (`ENCODING_PCM_32BIT`, s32_le, 4 B); track built with it, content scaled by `<<8` | deep path live at track level; **ear verdict pending** | measured end to end 2026-12-15 (§9): `min=122944` proves the 4-byte request reached the HAL |
| ZX507 (API 28, AudioTrack DIRECT) | Java FLAC → 24-bit packed LE | only `ENCODING_PCM_16BIT` (`enc=2`) — framework has no deep PCM field; blind probe for 21/22 returned `-2` | 16-bit at the file's native rate (88.2 kHz measured), TPDF dither | Android 9's `AudioFormat` defines neither `PCM_24BIT_PACKED` nor `PCM_32BIT`, so there is nothing to hand to `AudioTrack`; the HAL's declared `PCM_32_BIT` is unreachable through public API |
| ZX507 (API 28, AAudio opt-in) | same | `PCM_I16` only; `PCM_I24_PACKED` → `-883`, EXCLUSIVE → SHARED | 16-bit through the mixer, TPDF | `PCM_I24_PACKED` carries the header annotation “Available since API level 31”, and this HAL also refused it on its own path (`-883 = AAUDIO_ERROR_INVALID_FORMAT`) — both facts recorded honestly by `describeSharingMode` / `depthReport` |
| KANN ALPHA (API 28) | same | only 16-bit: probe gave `direct24=[]`, AAudio `-883` | 16-bit, TPDF | their HAL keeps S24_3LE/S24_LE/PCM_32_BIT inside its own USB/DSD path (`iriver.usbaudio.mode=dop`), not on the primary/direct port we occupy |
| Android 12+ (API 31+) — not yet owned | same | public `ENCODING_PCM_24BIT_PACKED = 21 (0x15)` in AudioTrack **and** `AAUDIO_FORMAT_PCM_I24_PACKED` | real 24-bit expected, no code change needed | both paths already resolve the encoding by probe and refuse to fake it |

> [!IMPORTANT]
> Getting hard 24-bit on a supporting device needs no new HAL capability: since Faza C+ the sink can also write a
> 4-byte sample container (`PcmContainer`), so the only remaining step is verification. Two knobs:
> * AudioTrack path: write the probed value into `enc24Verified` of that profile in `dac_drivers.json`
>   (`DirectDacSink.encodingFor()` tries it first, validated again by `AudioTrack.getMinBufferSize`).
> * AAudio path: nothing — `AAudioSink` already asks for packed whenever `supportsBitDepth(24)` and
>   reports the HAL's real answer through `getOutputFormat()`.
> The rule that never changes: **any resampling flattens to 16-bit** (the sinc/polyphase path is
> 16-bit), so a true 24-bit run must be measured with resampling off and rate = file rate.

---

## 4. Per-device notes (facts, evidence, open items)

### 4.1 Sony NW-ZX2 — `sony_nw_zx2` / `Zx2Driver` (API 17)

Evidence (`adb logcat -s Sky*`, canary `sky_test_wav_441k_16s.wav`):

```
SkyPM:        Sink na ten utwor: AudioTrack -> Direct DAC (PCM ? bit) [sony_nw_zx2/EXPERIMENTAL]
SkyDirectDac: AudioTrack DIRECT ok (rate=44100 ch=2 enc=2) bufor=49152 B (min=24576, x2)
SkyDirectDac: writePcm … direct=true            # headPos +~90 kB per 2 s = card consumes live
SkyDirectDac: gain: lustrzany 100 % (strumien 15/15)
```

HAL facts from `docs/device-dumps/NW-ZX2/`:
* `audio_policy.conf`: **one** output (`main`, `AUDIO_OUTPUT_FLAG_PRIMARY`), `44100`,
  `AUDIO_FORMAT_PCM_16_BIT`, devices `WIRED_HEADPHONE|WMPORT|WMPORTFIXED`. No DIRECT/RAW_OUT entry —
  yet our DIRECT track is accepted, so Sony's ICX HAL (`audio.primary.omap4.so`,
  `libicxaudioflinger.so`) opens direct paths outside the stock policy. That is why the profile stays
  `EXPERIMENTAL`: we have no policy declaration of the direct output.
* Route-key candidates from strings: `change_dac_route` (values `headphone|fixedline|line|speaker|tuner|directmic`),
  stream flag `highres`, HAL logs `set %s=%s` and `[[[ DAC OUTPUT = HEADPHONE ]]]`. Not confirmed →
  `routeParams` stays empty on purpose.

Open items: physical volume-button check in DIRECT; whether the HAL attenuates DIRECT itself (would
double-attenuate with the mirror); `/proc/asound/card*/codec*` (needs root) for `dac.chip`;
`dumpsys media.audio_flinger` **while playing** 96 kHz.

**192 kHz / 24-bit fix (code, not yet ear-verified on the unit).** The sink used to trust
`AudioTrack.getMinBufferSize(192000) > 0` and `STATE_INITIALIZED` only. On API 17 that is
arithmetic, not a HAL capability check: the track initialises but the HAL clamps to its
44.1 kHz policy rate, so 192 kHz frames fed a 44.1 kHz clock — the reported `ssh sh sh`
stretching. `Zx2Driver.rateLadder()` was dead code in production (no caller). It is now
consumed via `DriverRegistry.Resolved.rateLadder()` → `DirectDacSink.verifiedRates()`, and
`AudioTrackSink.configure()` caps the file rate **before** creating the track
(`pickVerifiedRate`: integer-ratio first — 192 kHz → 48 kHz, 176.4 kHz → 44.1 kHz,
88.2 kHz → 44.1 kHz), then flattens 24→16 with TPDF before resampling. A second guard
verifies `AudioTrack.getSampleRate()` after construction and retries once on the ladder
if the HAL clamps. Only ZX2 is affected: every other driver returns `null` from
`rateLadder()` without a snapshot. True 24-bit at the DAC remains impossible on this
ROM (API 17 `AudioFormat` has only `PCM_16BIT`/`PCM_8BIT`; policy declares `PCM_16_BIT`
only) — the 24→16 TPDF flatten at verified rates is the honest ceiling, not a bug.

**192 kHz decode speed (measured 2026-12-22, this unit).** After the cap, the remaining
`ssh sh sh` was CPU: the Java FLAC decoder ran at ~84% of realtime at 192 kHz
(probe ticks 810/1664/…/5056 ms over 6 s; process at ~98% of one core) and starved
the 278 ms AudioTrack buffer. MediaCodec is not a fallback here — `MediaExtractor`
reports no audio track for these 192 kHz FLACs, so `SourceFactory` falls back to the
Java decoder anyway. Fix: `FlacStreamDecoder.unaryZeros()` now scans a 64-bit word
once (`Long.numberOfLeadingZeros`) instead of `readBits(1)` per bit (each call
reloaded an 8-byte word via `load64`). Same semantics, same overflow/EOF behaviour.
Measured after: probe ticks 874/1877/…/7893 ms over 8 s and 20 s clean at ~100%
realtime (`tyki` deltas ~1003 ms). 96 kHz was always fine (half the decode load).
Known separate issue, not fixed here: a queue-restore seek into a file with
`seekPoints=0` can desync the decoder (`Zly typ subframe: 4` at ~1.2 s after a
restore); sequential decode from 0 is clean.

**Multi-core pump (measured 2026-12-22, this unit).** The OMAP4430 is dual-core
(Cortex-A9 `0xc09`); cpu1 is offline at idle but the hotplug governor brings it
up under load (`online` 0 -> 0-1, 1.008 GHz) — no root needed. `PcmPump` is now
split into a decode thread and a write thread joined by a 4-slot preallocated
ring (`PcmRingBuffer`); the stateful resampler stays single-threaded in the
write thread. Measured at 24/192 kHz: decode ~4800 ms + write ~2160 ms per
5023 ms window (two cores, position in realtime), probe ticks ~1000 ms/tick.
Phase 3 (URGENT_AUDIO priority) was not needed; Phase 4 (parallel frame decode)
not started. The split lives in `PcmPump`, so RAW, OpenSL ES and both Direct DAC
variants share it; ExoPlayer is untouched.

### 4.2 Astell&Kern SA700 — `ak_sa700` / `AkSa700Driver` (API 22, ACTIVE)

Measured: DIRECT accepted PCM 16-bit at 44.1/48/88.2/96/176.4/192 kHz; FLAC 24/48 and 24/44.1 through
DIRECT by ear: clean, no artefacts (the old hidden-encoding experiment did produce "sh sh sh").
`volumeStrategy = system`.

**2026-12-17 — 24-bit works here too.** Earlier notes said this ROM has no 24-bit encoding; that was
true only for the field names `pcm24BitEncoding()` recognises. The HAL probe found and used
`enc=21` (`ENCODING_PCM_8_24BIT`, aligned-32): `AudioTrack DIRECT ok (rate=48000 ch=2 enc=21, ramka
aligned32 (8_24, 4 B)) bufor=65536 B (min=32768, x2)`, with the DAC LED changing colour between a
16-bit and a 24-bit file. Base now carries `enc24Verified = 21` and `rates24Verified = [48000]`.

Open items: hardware volume buttons inside DIRECT (if the HAL ignores stream level → switch this row
to `mirror_software`), DAC chip name (`/proc/asound` via adb), route keys, 96 kHz `dumpsys`.
### 4.3 Astell&Kern SE100 — `ak_se100` / `AkSe100Driver` (API 23, measured)

Identity and audio topology read from the device (`docs/device-dumps/AK-SE100/`, plus
`deep_encoding_probe_2026-12-15.txt`): Android 6.0.1 / API 23, Exynos 7420 board `avl7420`, ALSA card
`avl7420-AK8157` with the pcm device `ak8157-spdif-0`.

**2026-12-17 — profile promoted to `ACTIVE`.** The in-app probe on this unit reported
`podsumowanie sondy: enc=21 (0x15, 24-bit, aligned32 (8_24, 4 B)) rates=[44100 … 384000] uzywalne=21`
and a 24-bit file really played at 96 kHz with `enc=21` (`min=16448`, exactly 2× the s16 figure), LED
colour changing between 16-bit and 24-bit files. The container question from the earlier note is
settled: our pipe writes aligned-32 for this encoding, so nothing blocks the depth any more.

Measured (in-app probe + playback of a 24-bit/96 kHz FLAC):

* DIRECT accepted in **all eight** rates: 44100, 48000, 88200, 96000, 176400, 192000, 352800, 384000 Hz —
  `AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=38400 B (min=8224, x2)`, no resample (`polyphase 96000→96000`).
* This ROM declares its own `AudioFormat` fields that AOSP does not have: `ENCODING_PCM_32BIT = 20` and
  `ENCODING_PCM_8_24BIT = 21`. The HAL **accepts** `enc=21` with `AUDIO_OUTPUT_FLAG_DIRECT` in every rate.
* The container of `enc=21` is aligned-32 (24-bit content inside a 4-byte frame), while the PCM pipe writes packed
  24-bit (3 bytes). Since Faza C+ the sink converts instead of refusing: `PcmContainer` widens each sample with exact
  bit shifts and `outContainer` makes the buffer/priming/UI follow the real frame width. The probe prefers `enc=21`
  over `enc=20` because the file content is 24-bit — quality of the samples, not the encoding number.
* `audio_policy.conf` of this build lists `PCM_16_BIT | PCM_8_24_BIT | PCM_32_BIT | DSD_DOP_BIT | DSD_NATIVE_BIT`
  in the **primary** output profile (no separate direct profile) with rates up to 384000 Hz — which matches the
  probe results. DSD over that profile is untested by us.

Open: ear check of hardware volume inside DIRECT, plus an ear check of the new 4-byte container path (§8) before this
row may claim 24-bit at the DAC.

candidate passes, put it into `enc24Verified` — that is the whole change.

### 4.4 Sony NW-ZX507 / ZX500 series — `sony_nw_zx500` / `SonyZx500Driver` (API 28, measured)

Identity read from the device (`docs/device-dumps/NW-ZX500Series/`): `ro.product.model=NW-ZX500Series`,
`ro.product.device=icx1295`, brand `SonyAudio`. There is **no** `ro.sony.walkman.model` on this build,
so the row matches on model + device — never on a guessed property.

What the HAL promises (their own files, not marketing):

```
audio_policy_configuration_highres.xml  primary port: PCM_16_BIT + PCM_32_BIT @ 44.1/48/88.2/96/176.4/192 kHz
                                        offload/direct port: + DSD (2.8 / 5.6 / 11.2 MHz)
getprop: audio.offload.disable=1, ro.audio.usb.period_us=20000, vendor.audio.lpa.enable=0
/proc/asound: blocked without root -> dac.chip stays empty
```

What our probe measured on the same machine (first DIRECT output, one run per process):

```
SkySinkAT:    ENCODING_PCM_24BIT_PACKED dla SDK 28 = 0 - ten Android nie zna kodowania 24-bit
SkyDeepEnc:   enc=2 (PCM 16-bit) @ 44100/48000/88200/96000/176400/192000 Hz -> PRZYJETE
SkyDeepEnc:   SDK 28: kandydaci glowbszych kodowan znane frameworkowi: brak
SkyDeepEnc:   [sonda slepa] enc=21 @ 44100: framework ODRZUCIL getMinBufferSize (-2)
SkyDeepEnc:   [sonda slepa] enc=22 @ 44100: framework ODRZUCIL getMinBufferSize (-2)
SkyDirectDac: AudioTrack DIRECT ok (rate=88200 ch=2 enc=2) bufor=141120 B (min=105600, x2)
SkySinkAT:    wejscie 24-bit, wyjscie 16-bit (16-bit 88200 Hz 2ch) - TPDF dither przed zapisem
```

Conclusion for this machine, stated plainly: **the mixer bypass works at every rate we probe**
(`rates16Verified` is now filled from measurement, not from the XML), and **24/32-bit PCM is not
reachable through AudioTrack on this ROM at all** — the framework refuses even to compute a buffer
size for encodings 21/22. The `PCM_32_BIT` in their policy file is real, but it lives behind Sony's
own player path (`libsonysweffect` / `libhqestreamer`), not behind the public API. AAudio remains an
opt-in experiment here: `-883` on packed and EXCLUSIVE degraded to SHARED.

### 4.5 Astell&Kern KANN ALPHA — `ak_kann_alpha` / `KannAlphaDriver` (API 28, measured)

Identity: `ro.product.model=KANN_ALPHA`, `ro.product.device=rk3326_mid`, board `rk30sdk`, vendor
Dreamus. ALSA card is visible without root: `AK_Audio - AK Audio`. Vendor properties say a lot and
authorize little: `ro.config.hifi_audio=1`, `ro.boot.audio.max.bitssample=32`,
`max.sample=384000`, `out.usb=1`, `out.spdif=1`, `src.enable=0` (their pipeline never resamples),
`iriver.usbaudio.mode=dop`. Strings inside `audio.primary.rk30board.so` name `PCM_FORMAT_S24_3LE`,
`PCM_FORMAT_S24_LE`, `AUDIO_FORMAT_PCM_8_24_BIT`, `AUDIO_FORMAT_PCM_32_BIT`,
`memcpy_to_p24_from_i16/_i32/_q8_23`, `pcm_config_direct`, `usb_dac`, `do_set_dac_volume`.

Measured with the in-app probe (Settings → *DAC w tym urządzeniu*):

```
SkyDacInfo: DAC snapshot: chip=0 [Audio]: AK_Audio - AK Audio, mikser=48000 Hz,
            direct16=[44100, 48000, 88200, 96000, 176400, 192000], direct24=[], usb=0, props=4
SkyDacInfo: sonda trasy: change_dac_route|dac_route|direct_dac|highres|hi_res|icx_audio|output_device
            -> HAL nie odpowiedzial
```

and with AAudio (the user's saved output variant on this unit):

```
SkyDirectDac: HAL odrzucil 24-bit packed (-883) - otwieramy ponownie w PCM 16-bit
SkyDirectDac: AAudio OK: 16-bit 44100 Hz 2ch (zadane 24-bit ...), SHARED (HAL zdegradowal EXCLUSIVE)
```

So the KANN ALPHA gets a real profile with **six measured DIRECT rates** and an honest `direct24=[]`.
Their deep formats live on the USB/DSD ports (`media.audio_policy` shows them only there), which is
why `enc24Verified` stays 0. Next probe to add: the vendor key `usb_dac` in
`DacInfo.ROUTE_KEY_CANDIDATES` — everything else already answered "nothing".

### 4.6 Generic Android 9+ (`aaudio_exclusive_api28`) and `generic_direct`

The AAudio profile has an empty `match`, so it wins on every Android 9+; the driver's own gate
(API ≥ 28 **and** loaded `.so`) decides what it may claim. If the gate fails, it deliberately behaves
like `generic_direct`: 16-bit ceiling, no mixer-bypass claim, no volume mirror.

### 4.7 Astell&Kern SP1000M — `ak_sp1000m` / `AkSp1000Driver` (EXPERIMENTAL) / API 23 (measured 2026-12-16)

**What the probe measured.** This ROM declares two deep encodings as `AudioFormat` fields and its HAL
accepts **both**, in all eight rates from 44100 to 384000 Hz:

```
SkyDeepEnc I SDK 23: kandydaci glowbszych kodowan znane frameworkowi: 20 (0x14), 21 (0x15) | pola AudioFormat:
           ENCODING_PCM_16BIT=2 ENCODING_PCM_32BIT=20 ENCODING_PCM_8BIT=3 ENCODING_PCM_8_24BIT=21 ENCODING_PCM_FLOAT=4
SkyDeepEnc I enc=20 (ENCODING_PCM_32BIT, 0x14, 32-bit, kontener s32_le (4 B)) @ 44100..384000 Hz -> PRZYJETE   (all 8)
SkyDeepEnc I enc=21 (ENCODING_PCM_8_24BIT, 0x15, 24-bit, kontener aligned32 (8_24, 4 B)) @ 44100..384000 Hz -> PRZYJETE   (all 8)
SkyDeepEnc I podsumowanie sondy: enc=21 rates=[44100 … 384000] uzywalne=21 direct16=[44100 … 384000]
```

It is the first machine where **both** 4-byte containers are available, which makes it the best test bed for
the alignment question: our preference rule picks `enc=21` (aligned-32, content stays 24-bit). If aligned-32
ever measures wrong on another device, this one can play the same file through `s32_le` and compare.

**What the playback log showed:** `AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=38400 B (min=8224, x2)` —
16-bit, because the file being played was 16-bit (`outputEncodingFor` only asks for a deep encoding when the
decoder hands over 24-bit samples). `min=8224` at 96 kHz is exactly the 16-bit figure we saw on SE100, so this
is not the §9 bug: probe and constructor agree that nothing deep was requested.

**Done after this capture:** profile `ak_sp1000m` (status `EXPERIMENTAL`) and `AkSp1000Driver` are in the
codebase; `rates16Verified` carries the eight measured rates, while `enc24Verified` stays 0 on purpose — the
number comes from this ROM's own field and is resolved live by the probe.

**Fix made right after this capture (why the first run stayed at `enc=2`).** `AkSp1000Driver` used to
raise the pipe ceiling only when `Snapshot.directEnc24 > 0`, but that field comes from
`AudioTrackSink.pcm24BitEncoding()`, which looks for fields named `ENCODING_PCM_24BIT[_PACKED]`. A&K ROMs
name theirs **`ENCODING_PCM_8_24BIT = 21`**, so the ceiling stayed 16 and a 24-bit file would have been
flattened with TPDF *before* the HAL probe ever ran. The driver now declares 24 like its A&K siblings; the
encoding number is still chosen by `DirectDacSink.outputEncodingFor` (base → framework fields → HAL probe)
and only used when `getMinBufferSize` accepts it at that rate and we can write the container.

**Done after that fix (same day):** a 24-bit PCM file played through DIRECT with
`SkyDeepEnc I sonda HAL-a: kodowanie 21 (0x15, 24-bit, aligned32 (8_24, 4 B)) przyjete w 44100 Hz z
FLAG_DIRECT - probujemy` and `AudioTrack DIRECT ok (rate=48000 ch=2 enc=21, ramka aligned32 (8_24, 4 B))
bufor=71456 B (min=35728, x2)`; the DAC LED changed colour between a 16-bit and a 24-bit file. Base now
carries `enc24Verified = 21`, `rates24Verified = [48000]` and `status: ACTIVE`.

**Open items:** ear-check the higher rates at 24-bit (176.4/192 kHz, then 352.8/384 kHz) before widening
`rates24Verified`, and check the hardware volume buttons inside DIRECT (`volumeStrategy = system`). The
match hints (`SP1000` / `sp1000`) are the public model
name — still confirm with `adb shell getprop ro.product.model ro.product.device`, because a wrong hint only
means the profile never binds.

### 4.8 Cayin N6Mk2 / N6ii — `cayin_n6mk2` / `CayinN6Mk2Driver` (EXPERIMENTAL) / Android 8.1 (API 27)

**Measured 2026-12-23** (unit attached, `E9C611C1`; dumps in
[`docs/device-dumps/Cayin-N6Mk2/`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/Cayin-N6Mk2/),
plan: [`direct-dac-cayin-n6mk2.md`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/direct-dac-cayin-n6mk2.md)).
Identity from `getprop`: `ro.product.model=N6MK2`, `ro.product.device=N6MK2Int`, `ro.hardware=qcom`,
`ro.build.fingerprint=HiBy/R6/R6:8.1.0/OPM1.171019.011/Cayin05131609`. ALSA card `msm8952-snd-card-mtp`
(Qualcomm MSM8917/8952 platform; no codec name visible without root, so `dac.chip` stays empty).

**HAL policy (the promising half).** `dumpsys media.audio_policy` shows output `direct_pcm`, flags
`0x0001` (DIRECT), declaring `AUDIO_FORMAT_PCM_16_BIT`, `PCM_8_24_BIT`, `PCM_32_BIT` and `PCM_FLOAT` in
nine rates (32000 … 384000 Hz). That is exactly the two 4-byte containers the internet note described
(24 bits low-aligned + sign extension, or `<<8`).

**The Java layer says no (the decisive half).** `DeepEncodingProbe` on this ROM reports:

```
SDK 27: kandydaci glowbszych kodowan znane frameworkowi: brak | pola AudioFormat:
        ENCODING_PCM_16BIT=2 ENCODING_PCM_8_24BIT... (no) — only 16BIT=2, 8BIT=3, FLOAT=4
```

Forced encodings 20/21/22 (both layouts, `ForceEncProbeActivity`) all fail at `getMinBufferSize = -2`,
and bypassing that gate with the constructor throws `IllegalArgumentException: Invalid encoding 21/22`.
So `enc24Verified` and `enc24Container` stay **0 on purpose**: the policy promises formats the Java API
cannot request, and guessing a number is the SA700 "sh sh sh" mechanism. `PCM_FLOAT` (enc=4) does work
at 96000/192000 Hz (`init=true`, `sameRate`, `realtimeRatio 0.97`, zero write errors) but the HAL builds
no DIRECT float output at 44100 Hz — a float path is a separate decision (cf. Sony), not recorded here.

**16-bit ladder (production sink, `DacProbeActivity`):** `direct=true`, `outRate == rate`, realtimeRatio
0.95–1.00, `backpressureWaits=0`, `lastWriteError=0` in all six rates 44100/48000/88200/96000/176400/192000;
352.8 and 384 kHz rejected by the probe. `min=13400` at 96 kHz (more conservative than SE100's 8224);
our `x2` gives 38400 B = 9600 frames = 100 ms.

**Float32 direct (measured 2026-12-23, after the integer negative above).** `ForceEncProbeActivity`
enc=4 across eight rates: DIRECT float32 builds in 48000/88200/96000/176400/192000 Hz (init,
`trackRate == rate`, zero write errors); 44100 Hz: buffer computed but the HAL builds no DIRECT float
output; 352.8/384 kHz: `getMinBufferSize = -2`. Production ladder (`depths 16,24`) then shows
`enc=4, outDepth=32, flatten16=false, outRate == rate` at exactly those five rates and
`enc=2, flatten16=true` at 44100 — the per-rate gate `prefersFloatOutput(device, rate)` in
`CayinN6Mk2Driver`, with no forced output rate (unlike Sony's 192 kHz mixer thread). Flinger evidence
mid-segment at 96 kHz/24-bit: a dedicated `AudioOut_32D`, `type 1 (DIRECT)`, `Sample rate: 96000 Hz`,
`HAL format: 0x5 (AUDIO_FORMAT_PCM_FLOAT)`, `Processing format: 0x5` — a real direct float output,
not the mixer. So 24-bit files reach the DAC at native rate in five of six rates, with the float
mantissa (24 bits) carrying every sample exactly (`PcmFloat`, scale 1/2²³, no dither).

**Code built for this unit (mechanism, not a number).** `enc24Container` in `dac_drivers.json` +
`DeepEncodingProbe.containerOf(int, int)` + `AudioTrackSink.containerFor(..., hint)` +
`DirectDacSink` passing the hint, and `CayinN6Mk2Driver.maxBitDepth(device, profile)` = 24 only when the
profile carries a verified (number + writable container) pair. On this unit the pair is absent, so the
ceiling stays 16 — the machinery is ready for any future ROM that names the encoding. Tests:
`Sp1000AndCayinDriversTest`, `DeepEncodingContainerTest`, `FourByteContainerMatrixTest`.

**Route keys:** every key answered "HAL nie odpowiedzial" (`change_dac_route`, `dac_route`, `direct_dac`,
`highres`, `hi_res`, `icx_audio`, `output_device`) — same as on ZX2/SA700: vendor-internal commands,
so no route parameters for this device.

**Open items (device):** ear check of hardware volume in DIRECT (`volumeStrategy=system` unverified);
whether HiByMusic's own player reaches `PCM_8_24_BIT` through a different (non-AudioTrack) path — if it
does, that path is not available to third-party apps and 16-bit + TPDF remains the honest ceiling.

**Route keys:** every key answered "HAL nie odpowiedzial" (`change_dac_route`, `dac_route`, `direct_dac`,
`highres`, `hi_res`, `icx_audio`, `output_device`) — same as on ZX2/SA700: those are vendor-internal commands,
so no route parameters for this device.

**Superseded by the 2026-12-23 measurement above.** The pre-measurement checklist (which API DTA uses,
whether HiByMusic shows `0x15` in the flinger, firmware/whitelist questions) is closed for this unit: the
framework has no deep encoding to ask for, so no number can be written into the base. If a future Cayin
firmware adds a vendor `AudioFormat` field, the `enc24Container` machinery above picks it up from the
`DeepEncodingProbe` reflection path without further code changes.

---

### 4.9 Astell&Kern CA1000 — `ak_ca1000` / `AkCa1000Driver` (EXPERIMENTAL, device never read)

**Nothing here is measured.** The profile and the driver exist so that the first connection of this unit
produces a real measurement instead of a guess. Evidence discipline enforced by `AkCa1000DriverTest`:
`dac.chip = ""`, `rates16Verified = []`, `rates24Verified = []`, `enc24Verified = 0`, empty route keys, and
identity hints limited to `CA1000` / `ca1000` so the profile cannot steal another A&K (the test asserts both
directions: a `KANN_ALPHA`/`rk3326_mid` snapshot never resolves to `ak_ca1000`, and a CA1000-labelled unit
never lands on `ak_kann_alpha`).

Why the hints are still provisional: "CA1000" is not a name we have read from the device, and public sources
disagree about which A&K model carries that code. Before any measurement is useful we need:

```
adb shell getprop ro.product.model ro.product.device ro.product.name ro.product.board \
                    ro.hardware ro.build.version.sdk ro.build.version.release
```

…then `match.modelContains` / `match.deviceContains` in the profile and `MODEL_HINTS` / `DEVICE_HINTS` in the
driver are replaced with those values. A wrong hint is harmless for other devices (the profile simply never
binds) but it blocks all diagnostics for this one.

Expected first results, based on the KANN ALPHA dump (§4.5) — same vendor family, same Android 9 generation:

* `AudioTrack + AUDIO_OUTPUT_FLAG_DIRECT` should be accepted; the rate ladder has to be run to fill
  `rates16Verified`.
* The A&K HALs of this generation expose their own deep encodings (`ENCODING_PCM_8_24BIT = 21`, sometimes a
  packed `S24_3LE`); whether *this* ROM exposes an `AudioFormat` constant we can request is exactly what the
  in-app probe answers. Until then `bitDepthMax = 24` is only a **request** — the sink falls back to 16-bit
  TPDF when nothing deep is accepted, and says so in the log.
* AAudio EXCLUSIVE requires an MMAP port in the vendor audio policy; KANN ALPHA has none, so unless this ROM
  differs, the new fifth output will open as **SHARED** (through the mixer) and AudioTrack DIRECT stays the
  better path. `SkyAAudioProbe` reports which one it is.

Full analysis and the copy-paste measurement protocol: [docs/direct-dac-kann-alpha-ca1000.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/direct-dac-kann-alpha-ca1000.md).

### 4.10 Astell&Kern SE200 — `ak_se200` / `AkSe200Driver` (API 23, measured 2026-12-18)

Pełny protokół i tabele: [direct-dac-ak-se200-sr25mkii.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/direct-dac-ak-se200-sr25mkii.md).
Zrzuty: [docs/device-dumps/AK-SE200/](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/AK-SE200).

- Tożsamość: `model=SE200`, `device=avl7420`, brand `iriver`. **`match.deviceContains` jest puste**,
  bo SE100 ma identyczny codename i `ro.hardware=samsungexynos7420`; wpis `ak_se100` jest w pliku
  wcześniej, więc ufanie codename'owi dałoby SE200-owi drabiny SE100.
- Karta ALSA bez roota: `AK4499Single` + pcm `ak8157-spdif-0` → AKM **AK4499** za AK8157 po SPDIF.
  `dac.chip` opisuje odczyt, nie nazwę handlową.
- Policy w starym formacie `/system/etc/audio_policy.conf`: formats `PCM_16_BIT|PCM_8_24_BIT|PCM_32_BIT|DSD_DOP_BIT|DSD_NATIVE_BIT`,
  rates do 384000 Hz, **bez osobnego profilu z `AUDIO_OUTPUT_FLAG_DIRECT`**. Mimo to `FLAG_DIRECT`
  przechodzi: osiem ratów × {16, 24} bitów skonfigurowało się bez resamplingu.
- Głębokość: `enc=21` przyjęty we wszystkich ośmiu ratach (`outDepth=32`, `flatten=false`),
  `enc=20` (`s32_le`) też, ale go nie używamy (kontener aligned32 = `enc=21`).
- Uczciwe zastrzeżenie: na Androidzie 6 tor DIRECT siedzi w watku miksera PRIMARY (`AudioOut_2`),
  nie w osobnym `AudioOut_D`. Zrzut pokazuje unity gain i zero chainów efektowych, więc próbki nie są
  przeliczane — ale nie nazywamy tego „osobnym output threadem”.

### 4.11 Astell&Kern &amp;Futura SR25 MKII — `ak_sr25_mkii` / `AkSr25MkIIDriver` (API 28, measured 2026-12-18)

Zrzuty: [docs/device-dumps/AK-SR25mkII/](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/AK-SR25mkII);
protokół jak wyżej (§ 4.10, ten sam dokument).

- Tożsamość: `model=SR25MKII`, `ro.boot.model=sr25mkii`; platforma identyczna z KANN ALPHA i CA1000
  (`rk3326_mid` / `rk30sdk` / `rk30board`) → **identyfikacja tylko po modelu**, wpis stoi przed
  profilem `aaudio_exclusive_api28`.
- HAL mówi wprost, więcej niż KANN Alpha: port primary przyjmuje `PCM_16_BIT`, `PCM_8_24_BIT` i
  `PCM_32_BIT` dla 44.1–192 kHz oraz osobno 352.8/384 kHz — dlatego drabina 24-bitowa jest pełna już
  na etapie deklaracji, a pomiar to potwierdza w każdym racie.
- Karta ALSA: `AK_Audio — Astell&Kern Hi-Fi Audio`; sam codec odcięty przez SELinux
  (`avc denied proc_asound`), więc `dac.chip` zostaje pusty.
- Watek wyjściowy to `AudioOut_D` z `HAL format: 0x4 (PCM_8_24_BIT)` w racie pliku — pełne,
  klasyczne ominięcie miksera, tak jak na KANN ALPHA.

### 4.12 Sony NW-WM1AM2 — `sony_wm1am2` / `SonyWm1Am2Driver` (API 30, zmierzone 2026-12-19)

Osobny profil dla młodszego brata ZX500 series: inny sprzet (`icx1298`, Android 11), wiec wlasna drabina
z wlasnego pomiaru. Przed ta zmiana urzadzenie lapal profil `aaudio_exclusive_api28` (pusty `match` zgarnia
kazdy Android 9+), czyli sciezka, ktora HAL Sony i tak degraduje z EXCLUSIVE do SHARED — gorsza niz dostepna.

Dlaczego nie „direct_pcm z PCM_32_BIT", o ktory pytal uzytkownik: `Settings → Sound quality and
compatibility → Hi-Res Streaming` przełącza plik polityki HAL-a (`audio_policy_configuration.xml` ↔
`audio_policy_configuration_highres.xml`). Zrzuty z urzadzenia roznia sie **jednym include** (a2dp); port
hi-res to `offload output` z `DIRECT|COMPRESS_OFFLOAD` (+ DSD 2,8/5,6/11,2 MHz), a AOSP nie puszcza zwyklego
PCM na porcie z `COMPRESS_OFFLOAD`. Dla naszej rury liczy sie `primary output`: PCM_16_BIT (+ PCM_32_BIT w
XML-u) do 192 kHz.

Pomiar (harness debug-only `DacProbeActivity` + nowy `ForceEncProbeActivity`, ktory gra na kodowaniu podanym
przez hosta — sonda produkcyjna celowo na kandydatach nie gra):

```
MEASURE|profile|id=sony_wm1am2|status=ACTIVE|enc24Verified=0
MEASURE|gate|driver=SonyWm1Am2Driver|supports=true|volumeStrategy=MIRROR_SOFTWARE
MEASURE|sink|depth=16|rate=192000|configured=true|direct=true|enc=2|outRate=192000|outDepth=16|flatten16=false
MEASURE|play_end|depth=16|rate=192000|realtimeRatio=1.04|backpressureWaits=0
MEASURE|sink|depth=16|rate=352800|configured=true|direct=true|enc=2|outRate=192000   <- resamplowanie!
forced enc=20 -> HAL nie buduje wyjscia DIRECT (44.1/96/192 kHz)
forced enc=22 -> framework odrzuca getMinBufferSize (-2)
forced enc=4  -> AudioTrack w natywnym racie, ale write() = -3, zero bajtow
dumpsys media.audio_flinger: AudioOut_D MIXER, 192000 Hz, HAL format AUDIO_FORMAT_PCM_32_BIT
```

Wniosek: bypass miksera dziala do 192 kHz w lacze 16-bit; powyzszej tej granicy framework resampluje (dlatego
te raty sa POZA `rates16Verified`), a zadne glebsze kodowanie nie jest osiagalne z Java API. Sciezka miksujaca
Sony jest 32-bitowa w 192 kHz — to ten `PCM_32_BIT` z XML-a, tylko ze to mikser, nie nasze DIRECT.

Pelny zapis: [direct-dac-sony-wm1am2.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/direct-dac-sony-wm1am2.md),
logi: [`profil_sony_wm1am2_2026-12-19.txt`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/sony_wm1am2/profil_sony_wm1am2_2026-12-19.txt),
[`force_enc_pomiar_2026-12-19.txt`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/sony_wm1am2/force_enc_pomiar_2026-12-19.txt).

## 5. Workflow for the next connected device (copy-paste)

This is the procedure that produced the ZX2 and SA700 rows; use it verbatim so new devices stay comparable.

**1. Identity + kernel/DAC (adb, no root needed unless `/proc` is blocked)**
```bash
mkdir -p docs/device-dumps/<MODEL>
adb shell getprop > docs/device-dumps/<MODEL>/props.txt
adb shell "ls -R /proc/asound" > docs/device-dumps/<MODEL>/asound_ls.txt
adb shell "cat /proc/asound/cards; cat /proc/asound/modules; cat /proc/asound/pcm" > docs/device-dumps/<MODEL>/asound.txt
adb shell "for f in /proc/asound/card*/codec*; do echo == $f; head -3 $f; done" > docs/device-dumps/<MODEL>/codecs.txt
```

**2. HAL policy + mixer state (idle and while playing)**
```bash
adb shell ls /system/lib/hw /vendor/lib/hw > docs/device-dumps/<MODEL>/hw_libs.txt
adb pull /system/etc/audio_policy.conf .        # Android 4.x   (ZX2 style)
adb pull /vendor/etc/audio_policy_configuration.xml .   # Android 5+
adb shell dumpsys media.audio_flinger > docs/device-dumps/<MODEL>/audio_flinger_idle.txt
# then play a 96 kHz file through Direct DAC and repeat:
adb shell dumpsys media.audio_flinger > docs/device-dumps/<MODEL>/audio_flinger_playing_96k.txt
strings <pulled audio.primary.*.so> | grep -iE 'direct|hifi|dac|bit_perfect|route|highres|walkman' \
        > docs/device-dumps/<MODEL>/hal_params.txt
```

**3. In-app probe (Settings → "DAC w tym urządzeniu")** — reads model/props, ALSA card+codec, HAL
mixer properties, `AudioDeviceInfo` rates (API 23+) and runs the **DIRECT rate ladder** for 16-bit
and, when the framework knows one, for a 24-bit encoding. Log filter:
```bash
adb logcat -s SkyDacInfo:* SkyPM:* SkyDirectDac:* SkyRaw:* SkyOpenSLBE:* SkyAAudioNative:* AudioFlinger:*
```

**4. Canary runs (Settings buttons)** — `Test: sygnał kanarkowy przez to wyjście` (16-bit/44.1) and the
24-bit canary (`test_tone24_button`). Each must be repeated for every output we own on that device:
Direct DAC/AudioTrack, Direct DAC/AAudio EXCLUSIVE, Direct DAC/AAudio SHARED (§ 6), RAW, OpenSL ES.

**4b. Encoding must match end-to-end.** The number in the probe line (`SkyDirectDac: sonda HAL-a: kodowanie NN …`) has to be the same as in `AudioTrack DIRECT ok (… enc=NN, ramka …)` and in `SkySinkAT: AudioTrack OK … enc=NN`. If they differ, the device is not the problem — that is the trap described in §9. A `min=` that jumps ~2×/4× above an older 16-bit measurement at the same rate is positive evidence the deep encoding really was requested.

**5. Record the row here first**, then mirror it into `assets/dac_drivers.json`
(`rates16Verified`, `rates24Verified`, `enc24Verified`, `volumeStrategy`, `routeParams`, `status`) and
— if the device needs its own decisions — add `dac/<Model>Driver.java`, a case in
`DriverRegistry.forProfile()`, an entry in `implementedProfileIds()`, and a driver test modelled on
`Zx2DriverTest`. Never hand-write rates into the JSON that did not come from step 3.

**6. Gate check:** Direct DAC must become selectable in Settings automatically once the profile has
`EXPERIMENTAL`/`ACTIVE` **and** a driver (`hasUsableDriver`). If it stays grey, the message names the
missing piece (profile id + status).

---

## 6. AAudio on Android 9+: two variants now exist (added this session)

**Update 2026-12-18 — AAudio is no longer a checkbox.** It is the **fifth output** in Settings
(`SinkType.AAUDIO_EXCLUSIVE`, radio `R.id.sink_aaudio_exclusive`), visible only when
`PlaybackManager.isAaudioOutputOffered()` (API 28 + loaded `libretroplayerpro_aaudio`). It reuses the
Direct DAC backend with AAudio forced on, so profile ladder / depth ceiling / volume mirroring stay
identical; when the gate fails it falls back to ExoPlayer once (no loop), and a stored
`DIRECT_DAC` + `direct_aaudio_output=true` pair migrates to the new sink on first start. The old
checkbox view and its wiring are gone from the UI, but `setUseAaudioOutput(...)` and both preference
keys still exist for compatibility.

Direct DAC can open its output as AAudio in **either** sharing mode; both are measured deliberately:

| Variant | Requested | Meaning of what the HAL answers | Where it is recorded |
|---|---|---|---|
| EXCLUSIVE (default, unchanged since Faza D) | `STREAM_SHARING_MODE_EXCLUSIVE` + `LOW_LATENCY` | if we get SHARED back → **HAL degraded us**, mixer in the path; sink says `"AAudio SHARED (HAL nie dal EXCLUSIVE)"` and `isDirectMode()` stays false | log `AAudio OK: … sharing=…`, UI line, this matrix |
| SHARED (new opt-in) | `STREAM_SHARING_MODE_SHARED` | baseline with mixer on purpose — lets us compare latency/depth/bit-perfectness against EXCLUSIVE on the same machine; sink says `"AAudio SHARED (bez EXCLUSIVE)"` and never calls it a degradation | same log line, `describeSharingMode(requested, actual)` |

Switches: Settings → Direct DAC → *Wyjście AAudio EXCLUSIVE* + sub-checkbox
*Tryb EXCLUSIVE (MMAP…)*; preference keys `direct_aaudio_output`, `direct_aaudio_exclusive`
(default **true**, so existing installs keep asking for EXCLUSIVE). Native side:
`aaudio.c nativeOpen(sampleRate, channels, bitDepth, sharingMode)` — the requested mode is stored and
compared with the actual one, because AAudio is the only output in this project that can tell us the truth.

**Matrix rows to fill per Android 9+ device:** EXCLUSIVE accepted? SHARED accepted? rate kept at file
rate? format kept (`I16` vs `I24_PACKED`)? frames-per-burst / buffer, and whether 24-bit packed ever
survives (expected only where the header allows it — `AAUDIO_FORMAT_PCM_I24_PACKED` and `AAUDIO_FORMAT_PCM_I32` are annotated "Available since API level 31" in the NDK header (r28/r30 identical), even though AAudio itself is API 26. Vendor HALs on API 28 sometimes accept packed anyway; a `getFormat()` answer of I24_PACKED in **SHARED** is only our own client format, so the DAC-side proof has to come from `dumpsys media.audio_flinger`).

---

### AAudio i Direct DAC po Fazie H — Direct DAC i AAudio mają osobne polityki (2026-12-18)

Do tej pory „Direct DAC” i „wyjście AAudio” dzieliły **jeden** profil urządzenia: ten sam backend
mógł zbudować AudioTrack `FLAG_DIRECT` albo strumień AAudio, a polityka (sufit bitowości, strategia
głośności) pochodziła z profilu DAP-a. Na urządzeniach A&K dawało to stan, którego użytkownik nie
chce: Direct DAC „dublował” AAudio, a regulacja sprzętowa producenta (`volumeStrategy: system`) była
podkładana pod strumień MMAP, który jej nie ma.

Od Fazy H:

| wyjście | profil polityki | rura |
|---|---|---|
| `DIRECT_DAC` | profil rozpoznany po tożsamości (`ak_kann_alpha`, `ak_ca1000`, `ak_sp1000m`, …) | `AudioTrack` + `AUDIO_OUTPUT_FLAG_DIRECT`; sink **pyta HAL-a** o kodowanie głębsze (`DeepEncodingProbe`: enc 20/21/22), dokładnie jak SE100 / SP1000M / M15 |
| `AAUDIO_EXCLUSIVE` | `aaudio_exclusive_api28` (`AaudioExclusiveDriver`, `mirror_software`) | strumień AAudio z drabiną prób (sharing mode × głębokość) |

Regułę rozdzielenia pilnuje czysta funkcja `PlaybackManager.policyProfileFor(SinkType, Entry,
List<Entry>)` plus testy `AaudioPolicySeparationTest`. Stary klucz preferencji
`direct_aaudio_output` nadal istnieje w pliku ustawień, ale **nie steruje już żadnym żywym
wyjściem** — o wyjsciu decyduje wyłącznie wybór sinka.

**Jak wymusić 24 bity w AAudio (drabina `AAudioSink.openLadder`):**

1. tryb wybrany przez użytkownika (EXCLUSIVE albo SHARED) + `PCM_I24_PACKED`,
2. **drugi** tryb udostępniania + `PCM_I24_PACKED` (MMAP często odrzuca głębokie formaty, mikser bywa
   jedynym, który je przyjmuje — i odwrotnie),
3. ten sam tryb co w 1. + 16 bitów,
4. drugi tryb + 16 bitów.

`halRejectedPcm24` idzie w górę dopiero gdy **obie** próby 24-bitowe zawiodą (`shouldMarkHalRejectedPcm24`).
Log z każdej próby: `AAudio: proba N/4: prosilismy o EXCLUSIVE / PCM 24-bit @ 88200 Hz -> HAL ODRZUCIL
open (kod -883 = INVALID_FORMAT)`, a osobna linia `AAudio glebia: …` mówi, co HAL realnie zwrócił.

> [!IMPORTANT]
> Trzy stany raportu głębokości (`AAudioSink.depthReport`) i tylko jeden jest dowodem:
> * EXCLUSIVE + I24_PACKED → kodowanie urządzenia, prawdziwe 24 bity omijające mikser;
> * SHARED + „I24_PACKED” → **nasz** format klienta; AudioFlinger może przekonwertować do formatu
>   wątku (zwykle 16-bit) — nagłówek NDK ostrzega wprost: „the lower precision bits may be ignored
>   by the device”;
> * 16-bit → świadome spłaszczenie TPDF.
>
> Weryfikacja na urządzeniu podczas grania: `adb shell dumpsys media.audio_flinger` → sekcja Output
> thread (`Format:`) oraz tabela Tracks (format tracka = `PCM_24_BIT_PACKED`, flagi z `MMAPNoIRQ`).


---

---

## 11. Session log — 2026-12-18: KANN ALPHA i CA1000 przyjęły `enc=21`; KANN ALPHA → ACTIVE

Użytkownik podłączył oba DAP-y i uruchomił sonę HAL-a oraz odtwarzanie w Direct DAC-u. Oba urządzenia
zalogowały to samo:

```
SkyDeepEnc   sonda HAL-a: kodowanie 21 (0x15, 24-bit, aligned32 (8_24, 4 B)) przyjete w 96000 Hz z FLAG_DIRECT - probujemy
SkyDirectDac AudioTrack DIRECT ok (rate=96000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=131136 B (min=65568, x2)
SkySinkAT    AudioTrack OK: 96000 Hz / 2 kan., bufor=131136 B (min=65568, x2, direct), enc=21
```

Co to zmienia w bazie (`app/src/main/assets/dac_drivers.json`):

| profil | `enc24Verified` | `rates24Verified` | status |
|---|---|---|---|
| `ak_kann_alpha` | 0 → **21** | [] → **[96000]** | EXPERIMENTAL → **ACTIVE** |
| `ak_ca1000` | 0 → **21** | [] (bez zmian) | zostaje **EXPERIMENTAL** |

> [!NOTE]
> Dlaczego KANN ALPHA dostaje ACTIVE, a CA1000 nie: reguła z javadoca `DacDriverDb` mówi, że status
> opisuje profil, którego drabiny zostały potwierdzone na urządzeniu. KANN Alpha ma zmierzoną drabinę
> 16-bit (sześć ratów) i plik 24-bit grał w 96 kHz ze zmianą koloru diody DAC-a — dokładnie ten sam
> zestaw dowodów, na którym od 2026-12-17 stoi `ak_sp1000m`. CA1000 ma tylko sondę głębokości: drabina
> rat nie została tam przebiegnięta, a wskazówki tożsamości nadal pochodzą z etykiety handlowej (brak
> `getprop`), więc wpis dalej jest zaproszeniem do pomiaru.

Dlaczego wcześniejszy odczyt (`direct24=[]`, 2026-12-14) był sprzeczny z dzisiejszym: tamta sonda
pytała tylko o kodowania znane frameworkowi po nazwie, a `ENCODING_PCM_8_24BIT` nie istnieje w SDK
publicznym przed API 31. `DeepEncodingProbe` pyta dziś refleksją po nazwie **i** numerem (20/21/22),
więc na ROM-ie A&K trafił ten sam numer, który SE100 i SP1000M mają od dawna w bazie.

> [!WARNING]
> To NIE jest jeszcze dowód na 24 bity w pozostałych ratach (44.1 / 88.2 / 176.4 / 192 kHz) ani na
> poprawność regulacji głośności w trybie DIRECT — oba punkty zostają na liście otwartej (§7).


## 7. What is *not* verified anywhere yet (honest list)

1. Physical volume buttons inside DIRECT on ZX2, SA700 and KANN ALPHA (mirror vs double attenuation)
   — ear test still pending; the strategy itself is now applied per profile (`mirror_software` on both
   Sony units, `system` on A&K, confirmed by `SkyDirectDac: setVolumeMirror: lustrzany poziom strumienia`).
2. `dac.chip` for every device (`/proc/asound/card*/codec*` blocked without root). KANN ALPHA gives the
   card name (`AK_Audio - AK Audio`) but not the codec.
3. Vendor route keys (`routeParams`) — nothing confirmed on any machine, so nothing is applied. The one
   untested candidate worth adding to `DacInfo.ROUTE_KEY_CANDIDATES` is A&K's `usb_dac`.
4. Runtime AAudio: two Android 9 machines measured (ZX507, KANN ALPHA) and **neither** ever gave
   EXCLUSIVE — both degraded to SHARED, so MMAP latency/stability and `getFramesRead`-based position
   remain unmeasured anywhere.
5. Real 24-bit output — the track now stands on a deep encoding on two machines (SE100 `enc=21` aligned-32,
   M15 `enc=22` s32_le; measured end to end in §9), but **zero devices are ear-verified**, so this matrix still
   claims only 16-bit + TPDF for what the listener hears. What is left: listen, then set `enc24Verified`
   (21 / 22) in `dac_drivers.json`. Next candidates after that: any API 31+ phone, where
   `ENCODING_PCM_24BIT_PACKED = 21` is public and needs no container conversion at all.
6. USB host / external DAC (UAC driver, Faza F4): no device has been checked as a host yet.

---

## 8. Measurement log — 2026-12-15: SE100 and FiiO M15 (first deep-encoding measurements)

Two DAPs were connected and measured with the in-app probe (`Ustawienia → Direct DAC`), dumps archived in
[docs/device-dumps/AK-SE100](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/AK-SE100)
and [docs/device-dumps/FiiO-M15](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/FiiO-M15)
(including `deep_encoding_probe_2026-12-15.txt`).

**What the probe had to become first.** The old candidate list was AOSP-only (`ENCODING_PCM_24BIT_PACKED = 21`
from API 31), so on these ROMs it found nothing and we concluded — wrongly — that the HALs refuse deep PCM.
[`DeepEncodingProbe`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/audio/DeepEncodingProbe.java)
now enumerates **every `ENCODING_*` field declared by this device's own `AudioFormat`** (reflection, no hard-coded
numbers), keeps the AOSP blind probe as a cross-check, and — crucially — classifies each accepted encoding by its
**sample container**, derived from the field name:

| Field name | Depth | Container | Bytes per sample our pipe can write | Usable for playback? |
|---|---|---|---|---|
| `ENCODING_PCM_24BIT_PACKED` (AOSP API 31+) | 24 | packed24 | 3 B ✔ | yes — preferred when accepted |
| `ENCODING_PCM_8_24BIT` (SE100, value **21**) | 24 | aligned-32 (`8_24`) | 4 B ✔ via `PcmContainer` | writer exists; **ear test pending** on SE100 |
| `ENCODING_PCM_32BIT` (M15 = **22**, SE100 = 20) | 32 | s32_le | 4 B ✔ via `PcmContainer` | writer exists; used only when nothing shallower was accepted |

Measured acceptance with `AUDIO_OUTPUT_FLAG_DIRECT`:

| Device | ROM-defined deep fields | Accepted in rates | What we actually play |
|---|---|---|---|
| SE100 (API 23) | `ENCODING_PCM_32BIT = 20`, `ENCODING_PCM_8_24BIT = 21` | `enc=21`: all eight rates 44100…384000 Hz | DIRECT 16-bit at the file's native rate + TPDF from a 24-bit decode |
| FiiO M15 (API 24) | `ENCODING_PCM_32BIT = 22` | `enc=22`: all eight rates 44100…384000 Hz | DIRECT 16-bit at the file's native rate + TPDF from a 24-bit decode |

> [!WARNING]
> **Why the container gate exists.** Feeding 3-byte samples into an output that expects a 4-byte frame shifts every
> sample boundary — that is exactly the defect behind the historical "sh sh sh" on SA700. During this measurement the
> probe *did* select `enc=21` on SE100 before any gate existed, and the sink started playing through it; the refusal
> landed the same day (`SkyDirectDac: sonda HAL-a: kodowanie 21 (aligned32 (8_24, 4 B)) przyjete w […], ale kontenera
> nie umiemy zapisac - zostajemy przy 16-bit z TPDF`), and nothing shipped to users through that path. The gate is now
> `PcmContainer.writable()` + the field-name classification in `DeepEncodingProbe`, pinned by unit tests
> (`DeepEncodingContainerTest`, `PcmContainerTest`, `FourByteContainerMatrixTest`): an encoding whose byte layout we
> cannot name never reaches the output, and one we can name is written with an explicit converter instead of a guess.

**Status of that step (implemented, not yet ear-verified).** The sink now writes the container the HAL asks for:
[`PcmContainer`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/audio/PcmContainer.java)
converts s16 / packed24 samples into aligned-32 (`8_24`) or `s32_le` frames — exact bit shifts, no dither, because
widening must stay lossless — and [`AudioTrackSink`](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/app/src/main/java/com/retro/playerpro/audio/AudioTrackSink.java)
sizes the buffer, the priming silence and the "Wyjście" line from that frame width (`outContainer`). Encoding choice is
made by `DeepEncodingProbe.chooseBest`, which prefers packed24 → aligned-32 → s32_le among the encodings this HAL
accepted. Byte layout and the per-device decision are pinned by `audio.PcmContainerTest` (21 cases) and
`audio.FourByteContainerMatrixTest` (11 cases). **What is still missing is the ear test on SE100 and M15**: until a
human confirms real music (not noise, no channel skew) through the 4-byte path, `enc24Verified` stays 0 in
`dac_drivers.json` and this matrix keeps saying 16-bit + TPDF for those two machines.
---

## 9. Session log — 2026-12-15 evening: the 4-byte container writer, and the `enc=2` trap

Two things happened after §8 was written; both are durable knowledge, so they live here too. The full
technical description of the container layer is now a document of its own:
[docs/pcm-sample-containers.md](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/pcm-sample-containers.md).

**What was built.** `PcmContainer` converts s16 / packed24 samples into the container the HAL declares —
aligned-32 (`8_24`, 4 B, sign-extended padding) or `s32_le` (4 B, content scaled by `<<8`). Widening is an
exact shift; narrowing to 16 bits is refused there and stays the job of `PcmDither` (TPDF). The sink keeps
one source of truth (`outContainer`) for frame width: buffer size, priming silence, position queries and the
UI line „Wyjście" all derive from it. `DeepEncodingProbe.chooseBest()` prefers packed24 → aligned-32 → s32_le
among the encodings this device accepted **in the rate being played**.

**What the first measurement showed.** The probe picked the deep encoding, but the track was still 16-bit:

```
SE100  SkyDirectDac: AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=76800 B (min=32800, x2)
M15    SkyDirectDac: AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=267616 B (min=133808, x2)
```

`min=32800` on SE100 vs the historical `min=8224` for 16-bit at the same rate — a 4× jump that only makes
sense if `getMinBufferSize` was asked about `enc=21`. Root cause: `DirectDacSink.createOutput()` re-derived
the encoding from `outFormat`, whose depth now means *frame width* (32), and the old guard
`bitDepth != 24 → PCM_16BIT` quietly downgraded it. No audio was corrupted (the base fell back to s16 + TPDF),
but no depth reached the DAC either. Fixed by taking the encoding from `configure()` (`lastOutputEncoding`)
instead of recomputing it, plus an invariant log in `AudioTrackSink.configure()`:

```
SkySinkAT: AudioTrack powstał z kodowaniem X, configure() proponowało Y - kontener, bufor i raporty idą za faktem
```

**Re-measured on both machines (same session), now consistent end to end:**

```
SE100  SkyDirectDac: sonda HAL-a: kodowanie 21 (0x15, 24-bit, aligned32 (8_24, 4 B)) przyjete w 96000 Hz z FLAG_DIRECT - probujemy
SE100  SkyDirectDac: AudioTrack DIRECT ok (rate=96000 ch=2 enc=21, ramka aligned32 (8_24, 4 B)) bufor=76800 B (min=32800, x2)
SE100  SkySinkAT:    AudioTrack OK: 96000 Hz / 2 kan., bufor=76800 B (min=32800, x2, direct), enc=21

M15    SkyDirectDac: sonda HAL-a: kodowanie 22 (0x16, 32-bit, s32_le (4 B)) przyjete w 96000 Hz z FLAG_DIRECT - probujemy
M15    SkyDirectDac: AudioTrack DIRECT ok (rate=96000 ch=2 enc=22, ramka s32_le (4 B)) bufor=245888 B (min=122944, x2)
M15    SkySinkAT:    AudioTrack OK: 96000 Hz / 2 kan., bufor=245888 B (min=122944, x2, direct), enc=22
```

No `HAL odrzucil glowbsze kodowanie`, no container-mismatch line. Frame arithmetic checks out: SE100's
76800 B = 9600 frames × (4 B × 2 ch) = 100 ms at 96 kHz. M15's `min=122944` is 15368 frames = 0,16 s of audio,
and the `x2` buffer we allocate there is 245888 B ≈ 0,32 s — comfortable, so no per-encoding multiplier change
is needed (corrected: an earlier draft of this section divided by frame bytes twice and reported ~0,64 s).

**Still open (the only thing standing between these rows and "24-bit at the DAC"):** the ear verdict. The
symptom-to-cause table for it is in [docs/pcm-sample-containers.md §7](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/pcm-sample-containers.md)
— near-silence means our value alignment inside the 4-byte frame is wrong, hard distortion means the `<<8`
scaling is wrong, noise/wrong tempo means a frame-width mismatch survived somewhere.
---

## 10. Session log — 2026-12-16: Cayin N6Mk2 and A&K SP1000M (and how to tell "16-bit on purpose" from the §9 bug)

Two more DAPs were connected. Neither needed a code change; both produced a lesson worth writing down.

**A&K SP1000M (API 23)** is the strongest HAL we have measured: it declares `ENCODING_PCM_32BIT = 20` and
`ENCODING_PCM_8_24BIT = 21` as ROM fields and accepts **both** in all eight rates, 44100 → 384000 Hz. Our
preference rule would take `enc=21` (aligned-32). Playback at 96 kHz showed:

```
SkyDeepEnc   I podsumowanie sondy: enc=21 (0x15, 24-bit, aligned32 (8_24, 4 B)) rates=[44100 … 384000] uzywalne=21 direct16=[44100 … 384000]
SkyDirectDac I AudioTrack DIRECT ok (rate=96000 ch=2 enc=2) bufor=38400 B (min=8224, x2)
```

`enc=2` here is **correct**, not the §9 bug: the file being played was 16-bit, so `outputEncodingFor()` never
asked for a deep encoding. The discriminator between "16-bit on purpose" and "the §9 wiring bug" is `min=`:

| Situation | What `min=` says |
|---|---|
| 16-bit source, s16 track (SP1000M today) | matches the historical 16-bit figure for that rate — SE100 and SP1000M both give **8224** at 96 kHz |
| §9 bug | `min=` jumps ~4× above the 16-bit figure (SE100: 32800 vs 8224) because `getMinBufferSize` was asked about a deep encoding while the constructor got s16 |

Because SP1000M accepts both containers, it is the machine to use if we ever need to separate an
*alignment* problem from a *scaling* problem: same file, `enc=21` (aligned-32) vs `enc=20` (`s32_le`).

**Cayin N6Mk2 (API 26)** bypasses the mixer at 96 kHz (`min=13400`, our buffer 38400 B = 9600 frames = 100 ms at 96 kHz) but
showed no `SkyDeepEnc` output in that capture. Android 8 has no deep PCM encoding in AOSP (24-bit packed is
API 31), so the likely answer is a platform ceiling rather than our gate — but it must be confirmed by
re-running with `-s SkyDeepEnc:* SkyDirectDac:* SkySinkAT:*`, because `measureDeviceCapabilities()` probes on
every DIRECT output creation from API 21 up and would print either the candidate list or an empty one.

**What these two devices still need before they get profiles:** `adb shell getprop ro.product.model
ro.product.device` (match strings — we do not guess them into `dac_drivers.json`), a full rate ladder from
Settings → „DAC w tym urządzeniu", and playback of a **24-bit** file so the deep path is exercised on
SP1000M. Raw logs: [AK-SP1000M](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/AK-SP1000M/deep_probe_2026-12-16.txt),
[Cayin N6Mk2](file:///Users/pawel/AndroidStudioProjects/RetroMusicPlayerPro/docs/device-dumps/Cayin-N6Mk2/direct_run_2026-12-16.txt).


## 12. Session log — 2026-12-19: Sony NW-WM1AM2 dostaje własny profil (i pułapka 352,8/384 kHz)

**Co weszło**

1. Profil `sony_wm1am2` (`status: ACTIVE`) + `SonyWm1Am2Driver` — tożsamość z odczytu
   (`NW-WM1AM2` / `icx1298`), drabina 16-bit z pomiaru (44.1–192 kHz), `enc24Verified = 0`,
   `volumeStrategy: mirror_software`. Rejestr stawia go przed `aaudio_exclusive_api28`.
2. Notatka `sony_nw_zx500` uzupełniona o pomiar 2026-12-19 (drabina, wymuszone kodowania, zrzut flingera).
3. Nowe narzędzie pomiarowe: `ForceEncProbeActivity` (wyłącznie `app/src/debug`) — tworzy `AudioTrack`
   z `FLAG_DIRECT` i **kodowaniem podanym przez hosta**, gra ton i raportuje `getMinBufferSize`,
   `getState()`, `getSampleRate()`, `realtimeRatio`. Produkcyjna `DeepEncodingProbe` celowo nie gra na
   kandydatach (historia SA700), więc bez tego harnessu nie mielibyśmy prawa wpisać żadnego numeru do bazy.

**Złapana pułapka pomiarowa**: przy 352,8 i 384 kHz `AudioTrack` z `FLAG_DIRECT` zgłasza
`configured=true`, `direct=true`, ale `getSampleRate()` zwraca **192000**. „Zainicjalizowany" ≠ „natywny".
Test `SonyWm1Am2DriverTest.databaseLaddersEncodeTheMeasurement` nie pozwoli teraz wciągnąć takiego ratu do
drabiny tylko dlatego, że konstruktor nie rzucił wyjątkiem.

**Weryfikacja**: `:app:testDebugUnitTest --tests "*Dac*" --tests "*Driver*"` → 133 testy, 0 failures
(w tym nowy `SonyWm1Am2DriverTest`, 11 przypadków). Na urządzeniach: WM1AM2 → `sony_wm1am2` /
`SonyWm1Am2Driver`; ZX507 bez regresji → `sony_nw_zx500` / `SonyZx500Driver`.

**Otwarte**: odsłuch na WM1AM2 (głośność przy DIRECT, zachowanie powyżej 192 kHz — być może uczciwsza jest
jawna odmowa zamiast cichego resamplingu), oraz brak jakiegokolwiek odczytu `dac.chip` (brak roota).
