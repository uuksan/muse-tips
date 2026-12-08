# Muse Tips

Kumpulan panduan praktis untuk pengguna [Muse](https://muse.ai) (personal AI agent dari Meta), ditulis dari setup yang sudah benar-benar jalan dan dipakai sehari-hari. Semua panduan di sini berbahasa Indonesia.

## Isi

- **[tts.md](tts.md) — Panduan Suara TTS Muse**
  Daftar semua suara TTS Muse dengan voice ID mentahnya, cara memakai perintah `tts` langsung (termasuk dialog dua suara dan `synthesize-script`), cara singkat pakai script `tts-suara.sh`, pengaturan yang dikunci untuk video baca koran, dan cara OpenCode memanggilnya. Ada versi Bahasa Indonesia dan English. Termasuk juga cara mencoba bahasa Jawa (`--language jv`).

- **[cara-ssh-ke-vm-muse.md](cara-ssh-ke-vm-muse.md) — Cara SSH ke VM Muse**
  Panduan lengkap dari nol: kenapa SSH langsung ke VM Muse tidak bisa, konsep reverse tunnel, buat kunci SSH dua arah, pasang `sshd` di VM, buka tunnel, buat alias `ssh muse`, sampai otomatisasi supaya tetap hidup setelah VM restart. Lengkap dengan script restore, supervisor tunnel, helper proxy, troubleshooting, dan checklist akhir.

## Catatan

- Semua nama host, alamat IP, username, dan fingerprint di panduan SSH adalah **contoh** — ganti dengan punyamu sendiri (bagian yang harus diganti ditandai `<seperti ini>`).
- Panduan SSH ditulis untuk VM Muse yang dikelola sistem Muse (hanya folder home yang bertahan setelah restart). Sesuaikan kalau setup-mu berbeda.
