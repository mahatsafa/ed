# Panduan memasang dan menjalankan engdis-bot

Panduan ini untuk pemakai baru, langkah demi langkah. Baca README dulu untuk tahu apa yang bisa
dan tidak bisa dikerjakan bot.

## Yang dibutuhkan

- Windows 10/11 dengan WSL2 (Ubuntu atau Kali). Jendela Chromium dari WSL tampil lewat WSLg,
  yang sudah ada di Windows 11 dan Windows 10 yang terbaru.
- Python 3.10 atau lebih baru (dicoba di 3.14), `git`, dan koneksi internet.
- Akun ed.engdis.com milikmu sendiri.

Cek WSL dan Python (di terminal WSL):

```bash
python3 --version
git --version
echo $DISPLAY $WAYLAND_DISPLAY
```

Baris terakhir harus menampilkan sesuatu (misalnya `:0 wayland-0`). Kalau kosong, jendela
Chromium tidak akan muncul. Jalankan `wsl --update` di PowerShell Windows, tutup semua terminal,
lalu buka lagi.

## 1. Pasang (sekali saja)

```bash
# unduh proyek
cd ~
git clone https://github.com/mahatsafa/ed.git engdis-bot
cd engdis-bot

# buat lingkungan Python dan pasang pustaka
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# unduh Chromium milik Playwright (sekitar 150 MB)
.venv/bin/python -m playwright install chromium
```

Kalau `python3 -m venv` gagal karena `ensurepip`, pasang dulu paketnya lalu ulangi:

```bash
sudo apt update
sudo apt install -y python3-venv
```

Kalau nanti Chromium tidak mau terbuka karena kekurangan pustaka sistem:

```bash
sudo .venv/bin/python -m playwright install-deps chromium
```

Cek bahwa bot terpasang:

```bash
.venv/bin/python bot.py --help
```

Kalau muncul daftar opsi (`--target`, `--buka`, `--attach`, `--url`, ...), pemasangan berhasil.

## 2. Persiapan Chromium

Bot tidak membuka situs dengan browser bawaanmu. Bot memakai Chromium sendiri yang dibuka dengan
port debug 9222, supaya bot bisa menempel ke jendela yang kamu pakai login.

Hal yang perlu kamu tahu:

- Chromium dibuka oleh bot (`--buka`). Kamu tidak perlu membuka manual.
- Profilnya disimpan di `~/.engdis-chrome-profil`. Login pertama kamu tersimpan di situ, jadi lain
  kali biasanya tidak perlu login lagi sampai sesinya kedaluwarsa.
- Mikrofon dibuat senyap otomatis (file `~/.engdis-hening.wav`). Mikrofon asli tidak dipakai.
- Hanya satu Chromium bot yang boleh hidup pada satu waktu. Cek apakah port 9222 sudah dipakai:

  ```bash
  curl -s http://127.0.0.1:9222/json/version
  ```

  Kalau ada keluaran, sudah ada Chromium yang berjalan. Bot akan memakainya kembali.
  Kalau kamu ingin mulai bersih, tutup jendelanya dulu.
- Jangan menutup jendela Chromium selama bot bekerja.

## 3. Menjalankan

Buka terminal WSL, lalu:

```bash
cd ~/engdis-bot
.venv/bin/python bot.py --target real --buka
```

Setelah perintah itu, yang terjadi dan yang kamu lakukan:

1. Sebuah jendela Chromium muncul di layar Windows dan membuka ed.engdis.com. Terminal
   menampilkan tulisan "Login dan selesaikan verifikasi di jendela Chromium...".
2. Di jendela Chromium itu, kerjakan sendiri: login dengan akunmu, centang verifikasi kalau ada,
   lalu masuk sampai terlihat dashboard (daftar unit). Kalau mau mulai dari satu step tertentu,
   buka step itu.
3. Kembali ke terminal, tekan Enter. Bot mulai bekerja sendiri.
4. Selama bot bekerja, jangan klik apa pun di jendela Chromium dan jangan tutup terminal.
   Kamu bisa memantau log di terminal.
5. Bot berhenti sendiri kalau selesai, bertemu soal yang tidak dikenal, atau login habis.

Yang perlu kamu cek sesudahnya:

```bash
tail -30 logs/bot.log
cat logs/lewati_manual.txt
```

- `logs/lewati_manual.txt` berisi step atau halaman yang dilewati. Kerjakan itu manual di
  Chromium atau browser biasa.
- Kalau bot berhenti karena error, ada screenshot di folder `logs/` (file `.png`). Lihat gambar itu
  untuk tahu halaman mana yang membuatnya berhenti.
- Step Test, Quiz, dan Exam tidak disentuh bot. Kerjakan sendiri.
- Cek di dashboard unit mana yang belum "Completed!".

Menjalankan lagi setelah bot berhenti: Chromium masih terbuka dan login, jadi cukup:

```bash
.venv/bin/python bot.py --target real --attach http://127.0.0.1:9222
```

Bot lalu melanjutkan dari step yang belum selesai.

### Satu perintah (opsional)

```bash
sh jalan.sh
```

Dari folder mana pun di WSL, setelah menambah `alias edbot="sh ~/engdis-bot/jalan.sh"` ke `~/.zshrc`:

```bash
edbot
```

Isinya sama dengan `--buka`, log tersimpan di `logs/jalan_real.txt`.

### Uji kering (tidak menjawab apa pun)

```bash
.venv/bin/python bot.py --target real --buka --hanya-baca
```

Bot hanya berpindah dan mencatat rencana. Aman dicoba dulu untuk melihat step mana yang akan
dikerjakan dan mana yang akan dilewati.

### Sekolah lain di ed.engdis.com

```bash
.venv/bin/python bot.py --target real --buka --url "https://ed.engdis.com/nama-sekolah#/"
```

Ganti `nama-sekolah` dengan alamat sekolahmu. Alamat selain `https://ed.engdis.com/...` ditolak.

## Windows tanpa WSL (PowerShell)

Pasang Python 3.13 dan Git, lalu jalankan blok demi blok.

```powershell
cd $HOME
git clone https://github.com/mahatsafa/ed.git engdis-bot
cd engdis-bot
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

Buka Chrome dengan port debug (profil terpisah, wajib):

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$prof = "$HOME\chrome-tugas"
$url = "https://ed.engdis.com"
& $chrome --remote-debugging-port=9222 --user-data-dir=$prof $url
```

Di jendela Chrome itu, login dan buka dashboard secara manual. Lalu di PowerShell baru:

```powershell
cd $HOME\engdis-bot
$py = ".\.venv\Scripts\python"
& $py bot.py --target real --attach http://127.0.0.1:9222
```

Tutup Chrome itu setelah selesai, karena port debug tetap terbuka selama Chrome hidup.
Pada mode ini mikrofon senyap tidak diatur otomatis dan belum pernah saya uji di Windows. Soal rekam suara
kemungkinan tidak berhasil; kerjakan manual kalau begitu.

## Kalau ada masalah

- **Jendela Chromium tidak muncul:** cek `echo $DISPLAY $WAYLAND_DISPLAY` (harus berisi), jalankan
  `wsl --update`, lalu coba lagi. Kalau pesan error menyebut pustaka kurang, jalankan
  `install-deps` di atas.
- **"Port 9222 sudah ada browser":** ada Chromium lain yang hidup. Pakai itu atau tutup dulu.
- **"Tab 'ed.engdis.com' tidak ditemukan":** di Chromium port 9222 belum ada tab ed.engdis.com.
  Buka dan login dulu, lalu jalankan ulang.
- **Bot berhenti dengan "Tidak ada kemajuan":** step itu butuh dikerjakan manual (misalnya ada
  dikte). Kerjakan, lalu jalankan bot lagi.
- **Login habis:** login ulang di jendela Chromium yang sama, lalu jalankan lagi.
- **Layar kosong sebentar:** normal, bot menunggu soal dirender sampai 15 detik.
- **Soal tidak dikenal:** lihat screenshot terakhir di `logs/`. Itu jenis soal yang belum ada
  handler-nya, kerjakan manual.

## Uji otomatis (opsional, untuk pengembang)

Uji ini memakai halaman tiruan dan butuh file `.env` yang terisi (nilainya bebas, hanya untuk login
halaman tiruan; jangan pakai password aslimu):

```bash
cp .env.example .env
printf 'ENGDIS_USER=uji\nENGDIS_PASS=uji\n' > .env
```

```bash
.venv/bin/python test_mock.py
```

Lamanya sekitar 10 menit. Jalankan di foreground, jangan dengan `&`.
