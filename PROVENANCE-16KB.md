# ffmpeg-kit-react-native (16KB page-aligned)

Een fork van [`beedeez/ffmpreg-kit-react-native`](https://github.com/beedeez/ffmpreg-kit-react-native)
(zelf afgeleid van het gearchiveerde [`arthenica/ffmpeg-kit-react-native`](https://github.com/arthenica/ffmpeg-kit-react-native), MIT),
met één verschil: de gebundelde ffmpeg-kit-AAR is vervangen door een **16KB
page-aligned** build uit bron.

## Waarom

Android 15 (targetSdk 35) ondersteunt 16KB memory-pages. Google Play eist dat
native `.so`-libs op 16KB-grenzen zijn uitgelijnd (ELF LOAD-segment `p_align =
0x4000`). De originele arthenica-AAR is 4KB-aligned (`0x1000`) en arthenica is
sinds medio 2025 gearchiveerd, dus die komt er niet meer. Zonder 16KB weigert
Play de AAB.

## De AAR

`android/libs/ffmpeg-kit-main-16kb-6.1.4.aar`

- Gebouwd uit bron van [`JamaisMagic/ffmpeg-kit-16KB`](https://github.com/JamaisMagic/ffmpeg-kit-16KB)
  (arthenica-fork met de `-Wl,-z,max-page-size=16384`-flag + NDK r27d-compat).
- Config: **LGPL** — `./android.sh --enable-lame` (LAME MP3-encoder, LGPL).
  **GEEN** `--enable-gpl` / `--enable-x264`; geen gnutls (de app doet alleen
  lokale ffmpeg-ops, geen TLS). Video-H.264 loopt via `h264_mediacodec`
  (Android hardware-encoder).
- ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`. De 64-bit libs zijn geverifieerd
  `0x4000`-aligned.
- Build-recept + reproduceerbare CI:
  [`Audio-Launch/audio-launch` → `.github/workflows/build-ffmpeg-16kb.yml`](https://github.com/Audio-Launch/audio-launch/blob/master/.github/workflows/build-ffmpeg-16kb.yml).

## Licenties (corresponding source)

- **Wrapper** (`src/`, `android/`, `ios/`): MIT, van arthenica/beedeez.
- **FFmpeg**: LGPL v2.1+. Bron: <https://ffmpeg.org/download.html>.
- **LAME**: LGPL v2. Bron: <https://lame.sourceforge.io/>.
- Geen GPL-componenten. De volledige build-instructies staan in de CI-workflow
  hierboven, wat de LGPL "corresponding source"-plicht dekt.
