# engdis-bot

Bot otomatisasi browser (Python + Playwright) untuk mengerjakan latihan di platform belajar
`ed.engdis.com`. Dibuat sebagai proyek sekolah TKJ. Dikembangkan dan diuji dulu di halaman tiruan
(`mock*.html`), lalu dicoba di situs asli secara bertahap.

> **Status jujur (2026-12-03):** bot sudah berjalan di situs asli untuk beberapa jenis soal, tetapi
> **belum bisa mengerjakan seluruh kursus sendirian**. Bot sengaja berhenti kalau ragu (gagal tertutup),
> dan ada bagian yang harus dikerjakan manual (lihat "Batasan"). Periksa log setelah setiap jalan.

## Scope: apa yang dikerjakan bot

- **Menempel ke Chromium yang kamu buka sendiri** (mode attach, port debug 9222). Login dan verifikasi
  dilakukan manusia; bot tidak mengisi password.
- **Navigasi otomatis:** dari dashboard, buka unit, lesson, dan step pertama yang belum selesai, lalu
  mengerjakan halaman satu per satu dan menekan Next.
- **Jenis soal yang dikenali:** video (diputar beberapa detik), pilihan ganda, centang, dropdown,
  cloze dan pencocokan (seret kata), klasifikasi, urutan kalimat, kartu memori, soal menulis (editor),
  Start/rekam suara, dan Interact (dialog peran). Jawaban dipilih tanpa membaca kunci, jadi benar
  atau salah tidak dijamin.
- **Menangani Reminder** situs (jendela "aktivitas belum selesai"), menunggu soal yang telat dirender
  (maks. 15 detik), dan mencatat setiap hal yang dilewati.
- **Bukti, bukan asumsi:** tiap aksi diperiksa hasilnya; kalau gagal, bot menyimpan screenshot ke
  `logs/` lalu berhenti.

## Batasan (penting, baca sebelum memakai)

| Hal | Perilaku bot |
|---|---|
| **Step Test / Quiz / Exam** | Tidak pernah disentuh. Kerjakan sendiri. Judul step tak terbaca dianggap Test. |
| **Dikte (prOpenEnded)** | Dilewati dan dicatat ke `logs/lewati_manual.txt`. Mengisi dikte lewat bot (huruf "a" maupun kata acak) tidak tercatat selesai oleh situs. Step yang berisi dikte biasanya tidak bisa maju sampai dikte dikerjakan manual, jadi step itu ikut dilewati. |
| **"Let's review"** tanpa progress bar | Dilewati dan dicatat ke `logs/lewati_manual.txt`. |
| **Jenis soal baru / tak dikenal** | Bot berhenti dengan screenshot; tidak menebak. |
| **Interact dan rekam suara** | Ada handler (mik virtual senyap), tetapi belum terbukti tercatat selesai di situs asli. |
| **Kunci jawaban** | Tidak pernah menyentuh See Answer dan tidak membaca kunci. |
| **Cloudflare / captcha / verifikasi** | Tidak ada penyamaran dan tidak ada bypass. Verifikasi selalu dilakukan manusia di browser. |
| **Login kedaluwarsa** | Bot berhenti dan melapor; login ulang manual lalu jalankan lagi. |
| **Batas atas** | Maks. 400 step dan 3000 halaman per jalan, maks. 20 kotak teks per halaman; lewat batas = berhenti. |
| **Nilai** | Tidak ada jaminan nilai. Jawaban asal pilih. Pemilik akun bertanggung jawab atas hasilnya. |

Gunakan hanya di **akun milikmu sendiri**, dan hanya kalau sekolah/guru mengizinkan. Selalu cek
`logs/lewati_manual.txt` dan kerjakan sisanya sendiri.

## Cara pakai (WSL / Linux)

Setup sekali:

```bash
cd ~/engdis-bot
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install chromium
```

Cara paling mudah, bot membuka Chromium sendiri:

```bash
.venv/bin/python bot.py --target real --buka
```

1. Chromium terbuka (profil `~/.engdis-chrome-profil`, sesi login tersimpan, mikrofon senyap).
2. Login dan selesaikan verifikasi **secara manual**, buka dashboard atau step yang mau dikerjakan.
3. Tekan Enter di terminal; bot mulai mengerjakan.
4. Baca `logs/bot.log` dan `logs/lewati_manual.txt`. Kerjakan manual yang dilewati dan semua step Test.

Kalau kamu sudah membuka Chromium sendiri dengan port debug:

```bash
.venv/bin/python bot.py --target real --attach http://127.0.0.1:9222
```

Uji kering (tidak menjawab apa pun, hanya mencatat rencana):

```bash
.venv/bin/python bot.py --target real --buka --hanya-baca
```

Latihan di halaman tiruan (tanpa situs asli):

```bash
.venv/bin/python test_mock.py
.venv/bin/python bot.py --target mock --headed
```

### Windows (PowerShell, mode attach)

```powershell
# 1. Setup sekali saja
cd $HOME\engdis-bot
$py = "$HOME\AppData\Local\Programs\Python\Python313\python.exe"
& $py -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

```powershell
# 2. Buka Chrome dengan port debug (profil terpisah)
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$prof = "$HOME\chrome-tugas"
& $chrome --remote-debugging-port=9222 --user-data-dir=$prof https://ed.engdis.com
# Lalu login dan buka halaman soal secara manual.
```

```powershell
# 3. Jalankan bot di tab itu
cd $HOME\engdis-bot
.\.venv\Scripts\python bot.py --target real --attach http://127.0.0.1:9222
```

Tutup Chrome itu setelah selesai (port debug terbuka selama Chrome hidup).

## Dipakai di luar `https://ed.engdis.com/smktelkommlg#/login`

Bot tidak terikat ke satu sekolah. Selama situsnya `ed.engdis.com` dan tampilannya sama:

- **Mode `--attach`** (paling aman): buka sendiri alamat sekolahmu di Chromium port 9222
  (mis. `https://ed.engdis.com/<nama-sekolah>#/`), login manual, lalu jalankan
  `bot.py --target real --attach http://127.0.0.1:9222`. Bot mencari tab yang alamatnya memuat
  `ed.engdis.com`, jadi sekolah lain langsung cocok tanpa mengubah kode.
- **Mode `--buka`** dengan alamat sekolah lain: tambahkan `--url`.

  ```bash
  .venv/bin/python bot.py --target real --buka --url "https://ed.engdis.com/nama-sekolah#/"
  ```

  `--url` hanya menerima `https://ed.engdis.com/...` (host lain ditolak).
- **Domain lain atau platform lain: tidak didukung.** Selector (`.prMCQ__...`, `.learning__...`,
  dan sebagainya) ditulis untuk `ed.engdis.com`. Platform lain berarti selector baru, dan kamu bisa
  merekamnya dulu dengan `ambil_html.py --pantau` (di bawah).
- **Beda tema/versi sekolah:** kalau bot berhenti dengan "jenis soal tidak dikenal", kirim
  screenshot dari `logs/` atau rekam strukturnya dengan `ambil_html.py --pantau`, lalu tambah
  handler dan uji di `mock_real.html` / `mock_kursus.html` sebelum dijalankan lagi.

## Mode pantau dan rekam (untuk menambah handler baru)

- `ambil_html.py`: hanya membaca halaman (tanpa klik) dan menyimpan strukturnya ke `logs/`.
- `ambil_html.py ... --pantau`: pindah soal secara manual; tiap soal baru disimpan otomatis ke `logs/`
  (`<nama>01_...`, maksimal 40). Ctrl+C untuk berhenti. Contoh:
  `.venv/bin/python ambil_html.py --target real --attach http://127.0.0.1:9222 --nama les --pantau`
- `belajar.py`: merekam aksi manual (klik, ketik) untuk dijadikan handler.

## Log dan berkas

| Berkas | Isi |
|---|---|
| `logs/bot.log` | Catatan langkah. Password tidak pernah ditulis. |
| `logs/lewati_manual.txt` | Daftar step/halaman yang dilewati dan harus kamu kerjakan manual. |
| `logs/*.png` | Screenshot saat bot berhenti. |
| `.env` | (opsional, hanya mode login otomatis di mock) username/password; ada di `.gitignore`. |

## Penjelasan file

| File | Fungsinya |
|---|---|
| `bot.py` | Titik masuk: argumen, buka/tempel ke Chromium, panggil pengerjaan. |
| `pelajaran.py` | Inti situs asli: navigasi dan semua handler soal. |
| `tugas.py`, `login.py` | Alur tugas dan login untuk halaman tiruan (`mock.html`). |
| `helpers.py` | Logger, klik, tunggu elemen, screenshot saat gagal. |
| `belajar.py`, `diagnosa.py`, `ambil_html.py` | Alat rekam dan baca struktur halaman. |
| `mock.html`, `mock_real.html`, `mock_kursus.html` | Halaman tiruan untuk uji otomatis. |
| `test_mock.py` | Uji otomatis (satu proses). Harus lulus semua sebelum bot dijalankan di situs asli. |

## Menjalankan uji

```bash
.venv/bin/python test_mock.py
```

Jalankan di foreground dan satu proses (uji Ctrl+C memakai SIGINT; kalau dijalankan dengan `&`,
dua uji itu gagal palsu).

## Konsep singkat

- **Selector**: alamat sebuah elemen di halaman, misalnya `#username`.
- **Wait**: menunggu elemen siap, bukan jeda tetap. Locator Playwright melakukannya otomatis.
- **Gagal tertutup**: kondisi tidak jelas berarti berhenti dan melapor, bukan menebak.
