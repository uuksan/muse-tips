# Cara SSH ke VM Muse — Panduan Lengkap dari Nol

Panduan ini menjelaskan cara masuk ke VM Muse lewat SSH dari komputermu sendiri, dari awal sampai akhir, untuk kamu yang punya akun Muse tapi belum tahu apa-apa soal ini.

Di akhir panduan, kamu cukup mengetik ini di komputermu:

```bash
ssh muse
```

dan kamu langsung masuk ke VM Muse sebagai `root`.

> **Catatan:** panduan ini ditulis dari setup yang sudah benar-benar jalan dan dipakai sehari-hari. Semua nama, alamat IP, dan port di bawah ini adalah **contoh** — ganti dengan punyamu sendiri. Bagian yang harus diganti ditandai `<seperti ini>`.

---

## Daftar isi

1. [Gambaran besar: kenapa caranya begini](#1-gambaran-besar-kenapa-caranya-begini)
2. [Yang kamu butuhkan](#2-yang-kamu-butuhkan)
3. [Langkah 0: Minta Muse menyiapkan VM-nya](#3-langkah-0-minta-muse-menyiapkan-vm-nya)
4. [Langkah 1: Kunci SSH — dua arah](#4-langkah-1-kunci-ssh--dua-arah)
5. [Langkah 2: Pasang dan jalankan SSH server di VM Muse](#5-langkah-2-pasang-dan-jalankan-ssh-server-di-vm-muse)
6. [Langkah 3: Pastikan komputermu bisa dijangkau VM](#6-langkah-3-pastikan-komputermu-bisa-dijangkau-vm)
7. [Langkah 4: Buka reverse tunnel dari VM ke komputermu](#7-langkah-4-buka-reverse-tunnel-dari-vm-ke-komputermu)
8. [Langkah 5: Buat alias `ssh muse` di komputermu](#8-langkah-5-buat-alias-ssh-muse-di-komputermu)
9. [Langkah 6: Otomatisasi — biar tetap hidup setelah VM restart](#9-langkah-6-otomatisasi--biar-tetap-hidup-setelah-vm-restart)
10. [Pakai sehari-hari](#10-pakai-sehari-hari)
11. [Kalau gagal: troubleshooting](#11-kalau-gagal-troubleshooting)
12. [Keamanan](#12-keamanan)
13. [Yang tidak jalan (biar kamu tidak buang waktu)](#13-yang-tidak-jalan-biar-kamu-tidak-buang-waktu)
14. [Bonus: shortcut `opencode` dan CLI `muse-chat`](#14-bonus-shortcut-opencode-dan-cli-muse-chat)

---

## 1. Gambaran besar: kenapa caranya begini

### SSH itu apa?

SSH (Secure Shell) adalah cara masuk ke komputer lain lewat terminal, dengan koneksi terenkripsi. Kamu mengetik perintah di komputermu, perintah itu dijalankan di komputer tujuan, hasilnya dikembalikan ke layarmu. Transfer file juga bisa lewat jalur yang sama (dengan `scp` / `sftp`).

### Kenapa SSH langsung ke VM Muse tidak bisa?

VM Muse bukan VPS yang kamu sewa sendiri, melainkan VM yang dikelola sistem Muse:

- VM ini bergabung ke jaringan Tailscale sebagai perangkat `muse`, tapi hanya sebagai **client**: koneksi *keluar* bisa, koneksi *masuk* ditolak.
- Jadi `ssh root@<ip-tailscale-muse>` selalu gagal dengan `Connection refused`. Tidak ada pengaturan di dalam VM yang bisa mengubah ini.

### Solusinya: reverse tunnel

Karena VM tidak bisa didatangi, biarkan VM yang *mendatangi* komputermu — lalu pakai koneksi itu untuk masuk kembali ke VM. Inilah yang disebut **reverse SSH tunnel**.

```
Komputermu (port 2223)  <---- reverse tunnel ----  VM Muse (port 22/sshd)
```

- Sebuah proses SSH berjalan terus di VM Muse dan membuka tunnel ke komputermu.
- Artinya: port **2223 di komputermu** diteruskan ke port **22 (sshd) di VM Muse**.
- Dari komputermu, `ssh muse` sebenarnya menghubungi `localhost:2223`, lalu tunnel mengantarkannya ke VM.

Dua arah koneksi terlibat, jangan tertukar:

| Arah | Siapa ke siapa | Untuk apa | Kunci yang dipakai |
|---|---|---|---|
| Tunnel | VM Muse → komputermu | Membuka dan menjaga tunnel | Kunci milik VM |
| Sesi SSH | Komputermu → VM Muse (lewat tunnel) | Kamu masuk dan bekerja di VM | Kunci milik komputermu |

---

## 2. Yang kamu butuhkan

- [ ] **Akun Muse** (dan akses chat dengan Muse — ini jadi "terminal" awalmu, lihat Langkah 0).
- [ ] **Satu komputer milikmu** (Linux paling mudah; macOS/Windows juga bisa) yang:
  - bisa menjalankan SSH server (`sshd`),
  - bisa dijangkau dari VM Muse — paling mudah kalau keduanya ada di **jaringan Tailscale yang sama**,
  - sebaiknya menyala saat kamu butuh `ssh muse` (kalau komputermu mati, tunnel tidak bisa terbentuk).
- [ ] **Tailscale** terpasang di komputermu dan VM Muse sudah bergabung ke tailnet yang sama. (Di VM Muse, Tailscale sudah aktif sebagai client.)
- [ ] Satu port bebas di komputermu untuk tunnel — contoh di panduan ini: **2223**.

---

## 3. Langkah 0: Minta Muse menyiapkan VM-nya

Ini bagian yang paling membingungkan pemula, jadi mari diluruskan dulu:

> **Kamu belum punya SSH ke VM. Justru itu yang sedang dibuat.** Perintah-perintah setup awal tidak dijalankan lewat SSH, melainkan **lewat chat dengan Muse** — Muse punya terminal sendiri di VM-nya dan bisa menjalankan perintah untukmu.

Jadi: buka chat dengan Muse, dan minta ia menjalankan perintah-perintah di Langkah 1–2 dan 4. Setelah setup selesai, kamu tidak perlu lagi minta tolong untuk masuk — `ssh muse` langsung jalan dari komputermu.

Satu hal yang perlu kamu tahu soal VM Muse: **hanya folder home (`/home/hatch`) yang bertahan kalau VM restart.** Folder sistem seperti `/root`, `/etc`, dan `/usr/local/bin` bisa hilang dan kembali ke kondisi lama. Karena itu semua file penting setup ini disimpan di home, dan ada script restore otomatis (Langkah 6).

---

## 4. Langkah 1: Kunci SSH — dua arah

SSH memakai sepasang kunci: **private key** (rahasia, jangan pernah dibagikan) dan **public key** (boleh disebar). Yang masuk ke `authorized_keys` sebuah mesin hanyalah public key.

Kamu butuh **dua pasang kunci**, satu untuk tiap arah (lihat tabel di Bagian 1).

### 1a. Kunci komputermu (untuk masuk ke VM)

Di komputermu:

```bash
# Buat kunci ED25519 tanpa passphrase (supaya ssh muse tidak minta passphrase)
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""

# Lihat fingerprint-nya (catat, untuk verifikasi nanti)
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

Lalu kirim **public key**-nya (isi file `~/.ssh/id_ed25519.pub`) ke VM Muse — misalnya dengan memintanya ke Muse lewat chat, atau dengan menempelkannya saat setup. Public key ini harus masuk ke `authorized_keys` VM (lihat Langkah 2).

### 1b. Kunci VM Muse (untuk membuka tunnel ke komputermu)

Di VM Muse (minta Muse yang menjalankan):

```bash
ssh-keygen -t ed25519 -f /home/hatch/.ssh/id_ed25519 -N ""
cat /home/hatch/.ssh/id_ed25519.pub
```

Public key VM ini harus masuk ke `~/.ssh/authorized_keys` **di komputermu**, supaya VM boleh login ke komputermu untuk membuka tunnel:

```bash
# Di komputermu — tempel public key VM ke authorized_keys
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat >> ~/.ssh/authorized_keys <<'EOF'
<paste isi id_ed25519.pub milik VM di sini>
EOF
chmod 600 ~/.ssh/authorized_keys
```

> **Aturan yang tidak bisa ditawar:** private key (`id_ed25519` tanpa `.pub`) tidak pernah dikirim lewat chat, email, atau file sharing. Kalau ada yang memintanya, jangan berikan.

---

## 5. Langkah 2: Pasang dan jalankan SSH server di VM Muse

Semua perintah di bagian ini dijalankan **di VM Muse** (minta Muse yang menjalankan; sesi terminal Muse berjalan sebagai `root` dengan `HOME=/home/hatch`).

### 2a. Install openssh-server

```bash
apt-get update && apt-get install -y openssh-server
```

### 2b. Simpan paket .deb-nya di home (supaya bisa install ulang tanpa download)

VM Muse bisa restart dan kembali ke snapshot lama — saat itu `openssh-server` bisa hilang, dan download ulang belum tentu bisa. Jadi simpan file `.deb`-nya di home:

```bash
mkdir -p ~/workspace/system/ssh-restore/debs
apt-get install --download-only -y openssh-server
cp /var/cache/apt/archives/openssh-*.deb ~/workspace/system/ssh-restore/debs/
ls ~/workspace/system/ssh-restore/debs/
```

> Kalau `apt-get install --download-only` mengunduh dependensi lain juga, salin semuanya — `restore.sh` nanti menginstal semua `.deb` di folder itu dengan `dpkg -i`.

### 2c. Simpan config, host key, dan authorized_keys di home

Host key menentukan **fingerprint** VM — kalau host key berubah, SSH akan memperingatkanmu. Simpan agar fingerprint tetap sama setelah restore:

```bash
mkdir -p ~/workspace/system/ssh-restore
cp /etc/ssh/sshd_config ~/workspace/system/ssh-restore/
cp /etc/ssh/ssh_host_* ~/workspace/system/ssh-restore/

# authorized_keys yang persisten tinggal di home;
# restore nanti menyalinnya ke /root/.ssh/authorized_keys
mkdir -p /home/hatch/.ssh && chmod 700 /home/hatch/.ssh
cat >> /home/hatch/.ssh/authorized_keys <<'EOF'
<paste isi id_ed25519.pub milik komputermu (dari Langkah 1a) di sini>
EOF
chmod 600 /home/hatch/.ssh/authorized_keys
mkdir -p /root/.ssh && cp /home/hatch/.ssh/authorized_keys /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
```

Cek fingerprint host key VM (catat — ini yang akan kamu verifikasi saat pertama kali `ssh muse`):

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### 2d. Jalankan sshd dan verifikasi

```bash
mkdir -p /run/sshd
/usr/sbin/sshd
ss -tln | grep ':22 '
```

Kalau ada baris `LISTEN ... :22`, sshd sudah jalan.

---

## 6. Langkah 3: Pastikan komputermu bisa dijangkau VM

Tunnel dibuka **dari VM ke komputermu**, jadi komputermu harus menjalankan SSH server dan bisa dihubungi VM.

### 3a. Jalankan sshd di komputermu

Linux (Debian/Ubuntu):

```bash
sudo apt-get install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh   # pastikan active (running)
```

macOS: aktifkan *Remote Login* di System Settings → General → Sharing.
Windows: pasang OpenSSH Server lewat Settings → Apps → Optional features, lalu jalankan servicenya.

### 3b. Tes dari VM ke komputermu

Di VM Muse (minta Muse menjalankan), tes koneksi ke komputermu lewat alamat Tailscale-nya:

```bash
ssh -o ConnectTimeout=10 -o BatchMode=yes <user-pc>@<ip-tailscale-pc> 'whoami; hostname'
```

Ganti `<user-pc>` dengan username di komputermu dan `<ip-tailscale-pc>` dengan IP Tailscale komputermu (lihat di aplikasi Tailscale, formatnya `100.x.x.x`).

Kalau tes ini gagal, tunnel tidak akan bisa terbentuk — perbaiki dulu konektivitasnya (Tailscale di kedua sisi, sshd di komputermu jalan, firewall mengizinkan port 22).

---

## 7. Langkah 4: Buka reverse tunnel dari VM ke komputermu

### 4a. Perintah tunnel

Di VM Muse:

```bash
ssh -n -o ConnectTimeout=10 -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=15 -o ServerAliveCountMax=3 \
  -i /home/hatch/.ssh/id_ed25519 \
  -R 2223:127.0.0.1:22 -N <user-pc>@<ip-tailscale-pc>
```

Artinya, satu per satu:

| Opsi | Artinya |
|---|---|
| `-n` | Jangan baca stdin. **Wajib** kalau proses ini dijalankan di latar belakang dengan stdin `/dev/null` — tanpa `-n`, `ssh -N` langsung mati begitu stdin ditutup. Ini pelajaran yang didapat dengan cara yang susah: tunnel sempat putus tiap ~10 detik gara-gara ini. |
| `-R 2223:127.0.0.1:22` | Inti reverse tunnel: port 2223 di komputermu diteruskan ke port 22 di VM. |
| `-N` | Jangan jalankan perintah remote; hanya buka tunnel. |
| `-i /home/hatch/.ssh/id_ed25519` | Kunci milik VM (Langkah 1b). |
| `BatchMode=yes` | Jangan pernah minta password/interaksi — gagal saja kalau kunci tidak cocok. |
| `ExitOnForwardFailure=yes` | Kalau port 2223 tidak bisa dibuka, langsung mati (supaya supervisor tahu dan mencoba lagi, bukan diam-diam jalan tanpa forward). |
| `ServerAliveInterval=15` + `ServerAliveCountMax=3` | Kalau koneksi mati, ketahuan dalam ~45 detik. |
| `ConnectTimeout=10` | Jangan menggantung lebih dari 10 detik saat menyambung. |

### 4b. Kalau VM mencapai komputermu lewat proxy

Di VM Muse, koneksi ke jaringan Tailscale hanya bisa lewat **proxy HTTP runtime** (bukan koneksi langsung). Kalau setup-mu sama, tambahkan `ProxyCommand` dengan helper script ini.

Simpan sebagai `~/workspace/system/proxy_connect.py`:

```python
#!/usr/bin/env python3
# HTTP CONNECT proxy helper untuk SSH ke tailnet (port proxy: 3130).
# Membaca alamat proxy dari environment HTTPS_PROXY/https_proxy.
import os, sys, socket, base64, select
from urllib.parse import urlparse

host, port = sys.argv[1], int(sys.argv[2])
proxy_url = os.environ.get("HTTPS_PROXY") or os.environ.get("https_proxy") or ""
u = urlparse(proxy_url)
proxy_host, proxy_port = u.hostname, 3130
auth = ""
if u.username:
    creds = f"{u.username}:{u.password or ''}"
    auth = "Proxy-Authorization: Basic " + base64.b64encode(creds.encode()).decode() + "\r\n"
s = socket.create_connection((proxy_host, proxy_port), timeout=15)
s.sendall(f"CONNECT {host}:{port} HTTP/1.1\r\nHost: {host}:{port}\r\n{auth}\r\n".encode())
resp = b""
while b"\r\n\r\n" not in resp:
    chunk = s.recv(4096)
    if not chunk:
        sys.exit(1)
    resp += chunk
if b" 200 " not in resp.split(b"\r\n", 1)[0]:
    sys.stderr.write(resp.decode(errors="ignore"))
    sys.exit(1)

s.setblocking(False)
os.set_blocking(0, False)
os.set_blocking(1, False)

def send_all_sock(sock, data):
    view = memoryview(data)
    while view:
        _, w, _ = select.select([], [sock], [], 60)
        if not w:
            continue
        try:
            n = sock.send(view)
        except BlockingIOError:
            continue
        view = view[n:]

def write_all_fd(fd, data):
    view = memoryview(data)
    while view:
        _, w, _ = select.select([], [fd], [], 60)
        if not w:
            continue
        try:
            n = os.write(fd, view)
        except BlockingIOError:
            continue
        view = view[n:]

while True:
    r, _, _ = select.select([s, 0], [], [])
    if s in r:
        try:
            data = s.recv(8192)
        except BlockingIOError:
            data = b""
        if not data:
            break
        write_all_fd(1, data)
    if 0 in r:
        try:
            data = os.read(0, 8192)
        except BlockingIOError:
            data = b""
        if not data:
            break
        send_all_sock(s, data)
```

Lalu tambahkan ini ke perintah tunnel (dan ke semua perintah `ssh` dari VM ke tailnet):

```
-o ProxyCommand="python3 /home/hatch/workspace/system/proxy_connect.py %h %p"
```

> **Kalau koneksi langsung dari VM ke komputermu bisa** (misalnya tanpa proxy), hapus saja bagian `ProxyCommand` — perintah tunnel di 4a sudah cukup. Coba tanpa proxy dulu; pakai helper ini hanya kalau koneksi langsung gagal.

### 4c. Supervisor: biar tunnel hidup terus

Satu perintah tunnel saja tidak cukup — sekali putus (misalnya proxy tersendat), `ssh muse` mati sampai ada yang menyalakan lagi. Simpan supervisor ini sebagai `~/workspace/system/tunnel-supervisor.sh`:

```bash
#!/bin/bash
# Menjaga reverse tunnel tetap hidup: restart tunnel setiap kali putus.
while true; do
  # -n: wajib, lihat penjelasan di 4a.
  ssh -n -o ProxyCommand="python3 /home/hatch/workspace/system/proxy_connect.py %h %p" \
    -o ConnectTimeout=10 -o BatchMode=yes -o StrictHostKeyChecking=no \
    -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 \
    -i /home/hatch/.ssh/id_ed25519 \
    -R 2223:127.0.0.1:22 -N <user-pc>@<ip-tailscale-pc>
  echo "$(date '+%Y-%m-%d %H:%M:%S') tunnel exited, retrying in 10s" >> /home/hatch/workspace/system/tunnel-supervisor.log
  sleep 10
done
```

Jalankan di latar belakang (dari VM, minta Muse menjalankan):

```bash
setsid nohup bash ~/workspace/system/tunnel-supervisor.sh >/dev/null 2>&1 < /dev/null &
```

> Catatan soal `StrictHostKeyChecking=no` di sini: opsi ini hanya untuk koneksi **VM → komputermu sendiri** (mesin yang kamu pegang), supaya supervisor tidak berhenti menunggu konfirmasi host key. Jangan pakai opsi ini untuk arah sebaliknya — saat kamu `ssh muse` dari komputermu, host key **harus** dicek ketat (lihat Langkah 5).

### 4d. Tes pertama dari komputermu

```bash
ssh -p 2223 root@localhost
```

Kalau berhasil, kamu akan melihat prompt `root@<hostname-vm>`. Selamat — tunnel jalan.

---

## 8. Langkah 5: Buat alias `ssh muse` di komputermu

Supaya tidak perlu mengetik `ssh -p 2223 root@localhost` setiap kali, tambahkan ini ke `~/.ssh/config` di komputermu:

```ssh-config
Host muse
  HostName localhost
  Port 2223
  User root
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

Mulai sekarang, cukup:

```bash
ssh muse
```

**Saat pertama kali masuk**, SSH akan menampilkan fingerprint host key VM dan bertanya apakah kamu percaya. Bandingkan dengan fingerprint yang kamu catat di Langkah 2c:

```bash
# Di VM, untuk memastikan:
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Kalau cocok, ketik `yes`. Kalau **tidak cocok**, jangan lanjutkan — beri tahu Muse, karena bisa jadi host key berubah atau ada yang salah. Jangan pernah membypass pemeriksaan ini dengan `StrictHostKeyChecking=no` pada koneksi ke VM.

---

## 9. Langkah 6: Otomatisasi — biar tetap hidup setelah VM restart

VM Muse restart berkali-kali (pernah puluhan kali dalam sehari) dan kadang kembali ke snapshot lama. Tanpa otomatisasi, setiap restart berarti `ssh muse` mati sampai kamu memperbaikinya manual. Otomatisasi ini yang membuat setup ini praktis dipakai sehari-hari.

### 6a. Script restore (`~/workspace/system/ssh-restore/restore.sh`)

Satu script yang mengerjakan semuanya dari file-file yang tersimpan di home — install sshd dari `.deb` kalau hilang, kembalikan config + host key + `authorized_keys`, jalankan sshd, dan nyalakan lagi tunnel yang disupervisi. Jalankan sebagai root:

```bash
#!/bin/bash
# Restore ssh muse setelah VM restart, hanya dari file yang tersimpan di home.
# Jalankan sebagai root: bash ~/workspace/system/ssh-restore/restore.sh
set -e
DIR="$(cd "$(dirname "$0")" && pwd)"

echo "== 1. openssh-server =="
if [ ! -x /usr/sbin/sshd ]; then
  echo "sshd missing, installing from saved .deb files..."
  DEBIAN_FRONTEND=noninteractive dpkg -i "$DIR"/debs/*.deb || DEBIAN_FRONTEND=noninteractive apt-get install -f -y
else
  echo "sshd already present, skipping install"
fi

echo "== 2. sshd config + host keys (keeps fingerprint) =="
mkdir -p /etc/ssh
cp "$DIR/sshd_config" /etc/ssh/sshd_config
cp "$DIR"/ssh_host_* /etc/ssh/
chmod 600 /etc/ssh/ssh_host_*_key
chmod 644 /etc/ssh/ssh_host_*_key.pub
/usr/sbin/sshd -t && echo "sshd config ok"

echo "== 3. authorized_keys =="
mkdir -p /root/.ssh; chmod 700 /root/.ssh
cp /home/hatch/.ssh/authorized_keys /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys

echo "== 4. start sshd =="
mkdir -p /run/sshd; chown root:root /run/sshd; chmod 755 /run/sshd
if ! ss -tln | grep -q ':22 '; then
  /usr/sbin/sshd
fi
ss -tln | grep ':22 '

echo "== 5. reverse tunnel, port 2223 (supervised) =="
pkill -f 'ssh.*-R 2223:127.0.0.1:22' || true
pkill -f 'tunnel-supervisor\.sh' || true
sleep 1
setsid nohup bash /home/hatch/workspace/system/tunnel-supervisor.sh >/dev/null 2>&1 < /dev/null &
sleep 5

echo "== restore done =="
```

> Tips: `pkill -f` dengan pola yang muncul di baris perintahmu sendiri akan mematikan shell-mu sendiri. Pakai trik kurung siku (`[t]unnel-supervisor`) atau pola yang tidak cocok dengan perintah yang sedang kamu jalankan. Di script di atas, `tunnel-supervisor\.sh` ditulis dengan `\.` sebagian untuk alasan ini — hati-hati saat mengetik `pkill` manual.

### 6b. Pengecekan tiap menit (keepalive)

Satu pengecekan terjadwal (cron) di VM, tiap 1 menit, menjalankan script cek berikut. Logikanya:

- Cek sshd mendengarkan di `:22` (`ss -tln`).
- Cek proses tunnel SSH masih hidup (`pgrep -f '[R] 2223:127.0.0.1:22'`).
- Kalau salah satu hilang → jalankan `restore.sh`.
- Kalau semua sehat → diam, tidak mencatat apa-apa.

**Dua jebakan yang penting:**

1. **Jangan mengecek listener `:2223` di VM.** Listener `:2223` itu ada di *komputermu* (sisi remote dari `-R`), bukan di VM — di VM, `ss` untuk `:2223` akan selalu kosong. Proses `ssh -R` yang hidup adalah bukti forward-nya jalan (dengan `ExitOnForwardFailure=yes`, proses itu mati kalau forward gagal, dan supervisor menyalakannya lagi).
2. **Jangan pakai `flock` untuk mutex.** File descriptor lock bisa bocor ke proses tunnel yang berumur panjang dan memblokir semua pengecekan berikutnya. Pakai `mkdir` sebagai lock (dengan penghapusan lock basi berumur > 5 menit).

Jadwalkan dengan cron (atau penjadwal tugas Muse), misalnya tiap menit:

```bash
* * * * * bash /home/hatch/workspace/system/check-ssh-muse.sh
```

### 6c. Aturan mainnya

- Restore berjalan **diam-diam** (hanya dicatat di log, tidak ada laporan ke chat). Kamu tidak perlu melakukan apa-apa setelah VM restart — `ssh muse` hidup lagi sendiri dalam beberapa menit.
- Kalau VM restart dua kali dalam waktu sangat singkat (pernah terjadi, 29 detik), restore kedua bisa menimpa restore pertama — keepalive menit berikutnya akan membereskannya.

---

## 10. Pakai sehari-hari

### Masuk dan keluar

```bash
ssh muse        # masuk
exit            # keluar (atau Ctrl+D)
```

Di dalam `ssh muse`, kamu adalah `root` dengan `HOME=/root`. File-file Muse ada di `/home/hatch` — **simpan filemu di sana**, bukan di `/root`, karena `/root` tidak bertahan setelah VM restart.

### Transfer file

Dari komputermu (bukan dari dalam `ssh muse`):

```bash
# Ambil file dari VM ke komputermu
scp -P 2223 root@localhost:/home/hatch/nama-file /home/<user-pc>/

# Kirim file dari komputermu ke VM
scp -P 2223 /home/<user-pc>/nama-file root@localhost:/home/hatch/

# SFTP interaktif
sftp -P 2223 root@localhost
```

### Perintah yang berguna di dalam `ssh muse`

```bash
ls /home/hatch            # lihat file-file Muse
whoami; hostname          # pastikan kamu di VM yang benar
```

---

## 11. Kalau gagal: troubleshooting

| Gejala | Kemungkinan penyebab | Yang dilakukan |
|---|---|---|
| `Connection refused` di port 2223 | Tunnel sedang mati | Tunggu 1–2 menit (keepalive restore otomatis tiap menit), lalu coba lagi. |
| `Connection timed out` | Komputermu tidak terjangkau dari VM | Pastikan komputermu menyala, Tailscale jalan di kedua sisi, dan sshd di komputermu aktif. |
| `Permission denied (publickey)` saat `ssh muse` | Public key komputermu tidak ada di `authorized_keys` VM | Minta Muse mengecek `/root/.ssh/authorized_keys` dan `/home/hatch/.ssh/authorized_keys` di VM. |
| `Permission denied` saat VM membuka tunnel | Public key VM tidak ada di `authorized_keys` komputermu | Cek `~/.ssh/authorized_keys` di komputermu (Langkah 1b). |
| Peringatan host key berubah | Host key VM berubah (misalnya restore dari snapshot lama tanpa host key tersimpan) | Jangan bypass. Bandingkan fingerprint dengan `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` di VM. Kalau memang berubah karena restore, hapus entri lama di `~/.ssh/known_hosts` komputermu **hanya setelah yakin** itu VM-mu. |
| Tunnel putus tiap beberapa detik | `ssh -N` tanpa `-n` sementara stdin ditutup | Pastikan supervisor memakai `-n` (Bagian 7, 4a). |
| `ssh muse` mati setelah VM restart | Normal — restore butuh waktu | Tunggu beberapa menit. Kalau lebih dari ~5 menit masih mati, minta Muse mengecek log keepalive (`~/workspace/system/check-ssh-muse.log`) dan menjalankan `restore.sh`. |
| `pkill` malah mematikan shell sendiri | Pola `pkill -f` cocok dengan perintahmu sendiri | Pakai trik kurung siku, misal `pkill -f "[t]unnel-supervisor"`. |

---

## 12. Keamanan

- **Private key tidak pernah dibagikan.** Bukan lewat chat, bukan lewat email, bukan lewat file sharing. Hanya public key (`.pub`) yang boleh disebar.
- **Password dan PIN tidak dikirim lewat chat.** Termasuk password server, PIN HP, dan passphrase kunci.
- **Cek host key saat pertama kali.** Sekali kamu mengetik `yes` untuk fingerprint yang salah, kamu bisa tertipu di kemudian hari. Bandingkan dulu (Langkah 5).
- **Tunnel hanya meneruskan port 2223 di komputermu sendiri** (`localhost`), bukan membukanya ke internet. Orang lain di jaringanmu tidak bisa memakai tunnel ini kecuali mereka bisa login ke komputermu.
- **Akun `root` di VM.** `ssh muse` masuk sebagai root — hati-hati dengan perintah destruktif (`rm -rf`, dan sejenisnya). Kalau ragu, tanyakan dulu ke Muse.
- **Kunci yang sudah tidak dipakai, cabut.** Kalau kamu ganti laptop atau kunci, hapus public key lama dari `authorized_keys` di kedua sisi.

---

## 13. Yang tidak jalan (biar kamu tidak buang waktu)

- **SSH langsung ke IP Tailscale VM** (`ssh root@100.x.x.x`): selalu `Connection refused`. Tailscale di VM hanya client, tidak melayani koneksi masuk.
- **ngrok (paket gratis):** pernah dicoba sebagai jalan masuk, gagal lewat proxy egress VM. Jangan pakai ini untuk SSH.
- **Termius dari HP:** tidak ada jalur langsung dari HP ke VM. Butuh komputermu sebagai jump host, dan HP harus berada di Tailscale yang sama.
- **Membuka port / DMZ / port forwarding di router:** tidak relevan — VM Muse bukan di jaringan rumahmu, dan kamu tidak punya akses ke infrastruktur jaringannya.

---

## 14. Bonus: shortcut `opencode` dan CLI `muse-chat`

Dua hal ini bukan bagian dari SSH, tapi berguna begitu kamu sudah bisa `ssh muse`.

### Shortcut `opencode`

Di dalam `ssh muse`, perintah `opencode` awalnya tidak ditemukan: binari-nya ada di `/home/hatch/.opencode/bin` (di luar PATH root) dan `HOME=/root` membuat konfigurasinya tidak ketemu. Solusinya, wrapper di `/usr/local/bin/opencode`:

```bash
#!/bin/sh
# opencode wrapper: jalankan OpenCode dengan HOME=/home/hatch
HOME=/home/hatch exec /home/hatch/.opencode/bin/opencode "$@"
```

Pasang dan jadikan executable:

```bash
cp ~/workspace/system/ssh-restore/opencode-wrapper /usr/local/bin/opencode
chmod +x /usr/local/bin/opencode
opencode --version   # seharusnya menampilkan versi, mis. v2.3.2
```

Karena `/usr/local/bin` tidak bertahan setelah VM restart, `restore.sh` (Langkah 6a) memasang ulang wrapper ini setiap kali restore. Setelah itu, di dalam `ssh muse` kamu bisa langsung menjalankan mis. `opencode pair --remote --yes`.

### CLI `muse-chat`

Ada tool pihak ketiga, `muse-cli`, untuk chat dengan Muse dari terminal lewat `ssh muse`:

```bash
/home/hatch/muse-chat --version   # mis. muse-cli 0.3.16
/home/hatch/muse-chat chat        # chat dengan Muse dari terminal
```

Catatan: tool ini **tidak resmi** (dibuat pihak ketiga, bukan oleh Meta), dan login-nya butuh cookie browser muse.ai milikmu sendiri — cookie itu setara dengan akses penuh ke akun Musemu, jadi hanya kamu yang memutuskan apakah mau memakainya, dan jangan pernah kirim nilai cookie lewat chat.

---

## Checklist akhir

- [ ] Kunci SSH dua arah dibuat, public key saling ditukar (Langkah 1).
- [ ] `openssh-server` terpasang di VM, `.deb` + host key + config tersimpan di home (Langkah 2).
- [ ] `sshd` jalan di komputermu dan bisa dihubungi dari VM (Langkah 3).
- [ ] Tunnel supervisor jalan di VM (Langkah 4).
- [ ] `ssh -p 2223 root@localhost` berhasil dari komputermu (Langkah 4d).
- [ ] Alias `ssh muse` dibuat dan fingerprint host key sudah diverifikasi (Langkah 5).
- [ ] `restore.sh` + keepalive tiap menit aktif (Langkah 6).
- [ ] Coba restart VM (atau tunggu restart alami) dan pastikan `ssh muse` hidup lagi sendiri.

Selamat — sekarang kamu punya akses SSH ke VM Muse yang hidup terus, bahkan setelah VM restart berkali-kali.
