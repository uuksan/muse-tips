# Panduan Suara TTS Muse — tts.md

> Panduan ini ada dalam dua bahasa: **Bahasa Indonesia dulu, lalu English**.
> This guide is bilingual: **Bahasa Indonesia first, then English**.

---

# Bagian 1 — Bahasa Indonesia

## Apa ini?

TTS Muse adalah program lokal di VM ini, bukan layanan API dan bukan provider OpenCode:

- Program: `/opt/hatch/bin/tts`
- Perintah: `speak` (satu teks) dan `synthesize-script` (naskah multi-pembicara)
- Karena bukan API OpenAI-compatible, TTS ini **tidak bisa** ditambahkan sebagai provider di `opencode.jsonc`. Tapi OpenCode berjalan di VM yang sama dan punya bash tool, jadi OpenCode bisa memanggil program ini langsung (lihat "Dipakai dari OpenCode" di bawah).
- Suara default (`default`) adalah suara Muse yang sedang aktif saat ini, yaitu **Suara 3**.

## Daftar semua suara

| Nama singkat | Voice ID mentah (raw) | Keterangan |
|---|---|---|
| `suara3` | `avocado_v2:vg_id_f31` | **Suara 3 — suara video baca koran** (Kontan, Danantara, Como, Vape). Ini suara yang sudah dikunci Putri. |
| `suara1` | `avocado_v2:vg_id_f37` | Perempuan Indonesia, nada tinggi, antusias |
| `suara2` | `avocado_v2:vg_id_f32` | Perempuan Indonesia, nada sedang, ceria |
| `suara3-baru` | `avocado_v2:vg_id_f25` | Perempuan Indonesia, nada sedang, gembira |
| `cowok1` | `avocado_v2:vg_id_m27` | Laki-laki Indonesia, nada sedang-rendah, penasaran |
| `cowok2` | `avocado_v2:vd2_r8_rep1k_0363_v068_28k_g5k` | Laki-laki Indonesia, nada rendah, lembut, agak terpotong |
| `cowok3` | `avocado_v2:vg_id_m43` | Laki-laki Indonesia, nada sedang-rendah, tempo sedang-cepat |
| `default` | `default` | Suara Muse yang sedang aktif (saat ini Suara 3) |
| `ardi` | `id-ID-ArdiNeural` | Laki-laki, Microsoft Edge TTS (dipakai video Gemini). Butuh `edge-tts` terpasang. |
| `gadis` | `id-ID-GadisNeural` | Perempuan, Microsoft Edge TTS. Butuh `edge-tts` terpasang. |

Catatan: `edge-tts` **belum terpasang** di VM ini, jadi suara `ardi`/`gadis` akan dilewati script sampai dipasang (`pip install edge-tts`). Semua suara Muse di atas sudah dites dan berfungsi.

## Cara 1 — Raw: perintah `tts` langsung

Jalankan dari terminal di VM ini (atau lewat `ssh muse`).

### Satu suara, satu teks

```bash
# Bentuk paling sederhana (teks langsung di argumen)
/opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --language id --speed 115 \
  --output suara3-test.mp3 --text "Halo Putri, ini tes suara."

# Bentuk yang lebih aman untuk teks panjang (teks lewat stdin, tanpa masalah tanda kutip)
printf '%s' "Halo Putri, ini tes suara." | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f31 --language id --speed 115 \
  --output suara3-test.mp3 --text-stdin
```

### Opsi-opsi penting `tts speak`

| Opsi | Arti | Default |
|---|---|---|
| `--voice <id>` | Voice ID utama | `default` (Suara 3) |
| `--voice2 <id>` | Voice ID kedua, untuk dialog dua pembicara | — |
| `--voice-prefix "Pembicara 1: "` | Awalan penanda pembicara pertama | — |
| `--voice-prefix2 "Pembicara 2: "` | Awalan penanda pembicara kedua | — |
| `--language <kode>` | Kode bahasa: `id` untuk Indonesia, `en` untuk Inggris | `en` |
| `--speed <1-200>` | Kecepatan bicara | `100` |
| `--format <format>` | Format output | `mp3` |
| `--output <file>` | File hasil (mis. `narasi.mp3`) | — |
| `--text-stdin` | Baca teks dari stdin, bukan argumen | — |
| `--stream` | Keluarkan audio mentah ke stdout, bukan ke file | — |
| `--timeout-secs <detik>` | Batas waktu HTTP per permintaan | `120` |

### Bahasa Inggris

Bahasa default adalah Inggris (`en`), jadi untuk teks Inggris cukup hilangkan `--language id`:

```bash
printf '%s' "Hello Putri, this is a voice test." | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f32 --speed 115 \
  --output hello-test.mp3 --text-stdin
```

### Bahasa Jawa

Bisa dicoba dengan kode bahasa `jv` (dites 2026-12-08 dengan Suara 3, dan audionya keluar). Tapi suaranya tetap Suara 3 Indonesia, jadi pelafalannya mungkin masih terasa seperti orang Indonesia membaca teks Jawa — dengarkan dulu contohnya sebelum dipakai untuk narasi:

```bash
printf '%s' "Sugeng enjing, Putri. Piye kabare?" | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f31 --language jv --speed 115 \
  --output jawa-test.mp3 --text-stdin
```

Kalau hasil `jv` terdengar kurang pas, coba teks yang sama dengan `--language id` dan bandingkan.

### Dialog dua suara

```bash
/opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --voice2 avocado_v2:vg_id_m27 \
  --voice-prefix "Ani: " --voice-prefix2 "Budi: " \
  --language id --speed 115 --output dialog.mp3 \
  --text "Ani: Halo, selamat pagi. Budi: Pagi juga, Ani."
```

### Naskah multi-pembicara (file script)

`synthesize-script` mengubah file naskah berlabel pembicara menjadi satu file MP3, dengan chunking, sintesis paralel, dan penggabungan otomatis:

```bash
/opt/hatch/bin/tts synthesize-script \
  --script naskah.txt \
  --speaker Ani=avocado_v2:vg_id_f31 \
  --speaker Budi=avocado_v2:vg_id_m27 \
  --language id --speed 115 --output naskah.mp3
```

Opsi tambahannya: `--chunk-size` (maks. karakter per potongan, default 1200), `--concurrency` (maks. permintaan TTS bersamaan), `--timeout-secs` (default 300).

## Cara 2 — Singkat: script `tts-suara.sh`

Script ini membungkus perintah raw di atas dengan nama suara yang pendek. Lokasi script:

- Asli: `~/workspace/system/tts-suara.sh`
- Salinan: `~/workspace/your_files/tts-suara.sh`

```bash
# Lihat daftar semua suara
./tts-suara.sh list

# Satu suara (argumen ke-3 = speed, default 115; ke-4 = file output, opsional)
./tts-suara.sh "Halo Putri, ini tes suara." suara3
./tts-suara.sh "Halo Putri, ini tes suara." cowok1 100
./tts-suara.sh "Halo Putri, ini tes suara." suara2 115 hasilku.mp3

# Semua suara sekaligus (satu mp3 per suara, untuk dibandingkan)
./tts-suara.sh "Halo Putri, ini tes semua suara." semua
./tts-suara.sh "Halo Putri, ini tes semua suara." semua 100
```

Hasilnya:

- Satu suara: file `suara-<nama>-<waktu>.mp3` di folder yang sama dengan script (atau file output yang kamu sebutkan).
- Semua suara: file `suara-<nama>-semua.mp3` per suara, di folder yang sama dengan script.

## Pengaturan yang sudah dikunci (video baca koran)

Untuk narasi video baca koran, Putri sudah mengunci pengaturan ini (disetujui 2026-11-26):

- Suara: **Suara 3** (`avocado_v2:vg_id_f31`)
- Speed: **115**
- Jeda antar kalimat: **0,33 detik**
- Jeda antar segmen: **0,69 detik**

## Dipakai dari OpenCode

OpenCode tidak bisa memakai TTS ini sebagai provider, tapi agen OpenCode bisa memanggilnya lewat bash karena satu VM:

```bash
printf '%s' "teks narasi di sini" | /opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --language id --speed 115 --output narasi.mp3 --text-stdin
```

## Tips

- Teks panjang: selalu pakai `--text-stdin` (atau lewat script) supaya tidak bermasalah dengan tanda kutip.
- `speed` 1–200; 100 = normal, 115 = yang dipakai di video baca koran.
- Suara Edge TTS (`ardi`/`gadis`) hanya jalan kalau `edge-tts` sudah dipasang di VM (`pip install edge-tts`); kalau belum, script memberi tahu dan melewatinya, suara Muse tetap jalan.

---

# Part 2 — English

## What is this?

Muse's TTS is a local program on this VM, not an API service and not an OpenCode provider:

- Program: `/opt/hatch/bin/tts`
- Commands: `speak` (one text) and `synthesize-script` (multi-speaker script)
- Because it is not an OpenAI-compatible API, this TTS **cannot** be added as a provider in `opencode.jsonc`. But OpenCode runs on the same VM and has a bash tool, so OpenCode can call this program directly (see "Used from OpenCode" below).
- The default voice (`default`) is Muse's currently active speaking voice, which is **Voice 3 (Suara 3)**.

## All voices

| Short name | Raw voice ID | Description |
|---|---|---|
| `suara3` | `avocado_v2:vg_id_f31` | **Voice 3 (Suara 3) — the newspaper-reading video voice** (Kontan, Danantara, Como, Vape). This is the voice Putri locked in. |
| `suara1` | `avocado_v2:vg_id_f37` | Indonesian female, high pitch, enthusiastic |
| `suara2` | `avocado_v2:vg_id_f32` | Indonesian female, mid pitch, cheerful |
| `suara3-baru` | `avocado_v2:vg_id_f25` | Indonesian female, mid pitch, delighted |
| `cowok1` | `avocado_v2:vg_id_m27` | Indonesian male, medium-low pitch, intrigued |
| `cowok2` | `avocado_v2:vd2_r8_rep1k_0363_v068_28k_g5k` | Indonesian male, low pitch, velvety soft, slightly clipped |
| `cowok3` | `avocado_v2:vg_id_m43` | Indonesian male, mid-to-low pitch, moderate-to-fast, curious |
| `default` | `default` | Muse's currently active voice (currently Suara 3) |
| `ardi` | `id-ID-ArdiNeural` | Male, Microsoft Edge TTS (used in the Gemini video). Requires `edge-tts` installed. |
| `gadis` | `id-ID-GadisNeural` | Female, Microsoft Edge TTS. Requires `edge-tts` installed. |

Note: `edge-tts` is **not installed** on this VM yet, so the `ardi`/`gadis` voices are skipped by the script until it is installed (`pip install edge-tts`). All the Muse voices above have been tested and work.

## Method 1 — Raw: the `tts` command directly

Run from a terminal on this VM (or via `ssh muse`).

### One voice, one text

```bash
# Simplest form (text as an argument)
/opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --language id --speed 115 \
  --output suara3-test.mp3 --text "Halo Putri, ini tes suara."

# Safer form for long text (text via stdin, no quoting problems)
printf '%s' "Halo Putri, ini tes suara." | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f31 --language id --speed 115 \
  --output suara3-test.mp3 --text-stdin
```

### Important `tts speak` options

| Option | Meaning | Default |
|---|---|---|
| `--voice <id>` | Primary voice ID | `default` (Suara 3) |
| `--voice2 <id>` | Second voice ID, for two-speaker dialogue | — |
| `--voice-prefix "Speaker 1: "` | Label prefix for the first speaker | — |
| `--voice-prefix2 "Speaker 2: "` | Label prefix for the second speaker | — |
| `--language <code>` | Language code: `id` for Indonesian, `en` for English | `en` |
| `--speed <1-200>` | Speech speed | `100` |
| `--format <format>` | Output format | `mp3` |
| `--output <file>` | Output file (e.g. `narration.mp3`) | — |
| `--text-stdin` | Read text from stdin instead of an argument | — |
| `--stream` | Output raw audio bytes to stdout instead of a file | — |
| `--timeout-secs <seconds>` | HTTP timeout per request | `120` |

### English text

English is the default language (`en`), so for English text just leave out `--language id`:

```bash
printf '%s' "Hello Putri, this is a voice test." | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f32 --speed 115 \
  --output hello-test.mp3 --text-stdin
```

### Javanese

It can be tried with the language code `jv` (tested 2026-12-08 with Suara 3, and audio came out). But the voice is still the Indonesian Suara 3, so the pronunciation may still sound like an Indonesian speaker reading Javanese text — listen to a sample first before using it for narration:

```bash
printf '%s' "Sugeng enjing, Putri. Piye kabare?" | /opt/hatch/bin/tts speak \
  --voice avocado_v2:vg_id_f31 --language jv --speed 115 \
  --output jawa-test.mp3 --text-stdin
```

If the `jv` result sounds off, try the same text with `--language id` and compare.

### Two-voice dialogue

```bash
/opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --voice2 avocado_v2:vg_id_m27 \
  --voice-prefix "Ani: " --voice-prefix2 "Budi: " \
  --language id --speed 115 --output dialog.mp3 \
  --text "Ani: Halo, selamat pagi. Budi: Pagi juga, Ani."
```

### Multi-speaker script file

`synthesize-script` turns a speaker-labelled script file into a single MP3, with automatic chunking, parallel synthesis, and concatenation:

```bash
/opt/hatch/bin/tts synthesize-script \
  --script script.txt \
  --speaker Ani=avocado_v2:vg_id_f31 \
  --speaker Budi=avocado_v2:vg_id_m27 \
  --language id --speed 115 --output script.mp3
```

Extra options: `--chunk-size` (max characters per chunk, default 1200), `--concurrency` (max TTS requests in flight), `--timeout-secs` (default 300).

## Method 2 — Short: the `tts-suara.sh` script

This script wraps the raw commands above with short voice names. Script locations:

- Original: `~/workspace/system/tts-suara.sh`
- Copy: `~/workspace/your_files/tts-suara.sh`

```bash
# List all voices
./tts-suara.sh list

# One voice (3rd argument = speed, default 115; 4th = output file, optional)
./tts-suara.sh "Halo Putri, ini tes suara." suara3
./tts-suara.sh "Halo Putri, ini tes suara." cowok1 100
./tts-suara.sh "Halo Putri, ini tes suara." suara2 115 hasilku.mp3

# All voices at once (one mp3 per voice, for comparison)
./tts-suara.sh "Halo Putri, ini tes semua suara." semua
./tts-suara.sh "Halo Putri, ini tes semua suara." semua 100
```

Results:

- One voice: a file `suara-<name>-<timestamp>.mp3` in the same folder as the script (or the output file you named).
- All voices: one file `suara-<name>-semua.mp3` per voice, in the same folder as the script.

## Locked settings (newspaper-reading videos)

For the newspaper-reading video narration, Putri locked in these settings (approved 2026-11-26):

- Voice: **Suara 3** (`avocado_v2:vg_id_f31`)
- Speed: **115**
- Pause between sentences: **0.33 seconds**
- Pause between segments: **0.69 seconds**

## Used from OpenCode

OpenCode cannot use this TTS as a provider, but its agent can call it via bash since it is on the same VM:

```bash
printf '%s' "narration text here" | /opt/hatch/bin/tts speak --voice avocado_v2:vg_id_f31 --language id --speed 115 --output narasi.mp3 --text-stdin
```

## Tips

- Long text: always use `--text-stdin` (or go through the script) to avoid quoting problems.
- `speed` is 1–200; 100 is normal, 115 is what the newspaper-reading videos use.
- The Edge TTS voices (`ardi`/`gadis`) only work once `edge-tts` is installed on the VM (`pip install edge-tts`); until then the script says so and skips them, and the Muse voices still work.
