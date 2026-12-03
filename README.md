# engdis-bot

Bot browser (Python + Playwright) untuk membantu mengerjakan latihan di `ed.engdis.com`.
Proyek sekolah TKJ. Awalnya dibuat dan diuji di halaman tiruan (`mock*.html`), lalu dicoba
di situs asli sedikit demi sedikit.

Bot ini belum bisa mengerjakan satu kursus penuh sendirian. Kalau ragu, bot berhenti atau
melewati soal dan mencatatnya. Sisanya dikerjakan manual (lihat bagian Batasan).

## Scope

- Menempel ke Chromium yang kamu buka sendiri lewat port debug 9222. Login dan verifikasi tetap
  dilakukan manual; bot tidak mengisi password di situs asli.
- Dari dashboard, bot membuka unit, lesson, dan step yang belum selesai, mengerjakan halaman satu
  per satu, lalu menekan Next.
- Jenis soal yang ditangani: video, pilihan ganda, centang, dropdown, cloze dan pencocokan (seret
  kata), klasifikasi, urutan kalimat, kartu memori, soal menulis, rekam suara, dan Interact.
  Jawaban dipilih tanpa membaca kunci, jadi benar atau salah tidak dijamin.
- Jendela Reminder dari situs ditangani, dan soal yang telat dirender ditunggu sampai 15 detik.
- Setiap aksi diperiksa hasilnya. Kalau gagal, bot menyimpan screenshot ke `logs/` lalu berhenti.

## Batasan

- Step Test, Quiz, dan Exam tidak pernah disentuh. Kerjakan sendiri. Judul step yang tidak
  terbaca dianggap Test.
- Dikte dilewati dan dicatat di `logs/lewati_manual.txt`. Dikte yang diisi bot (huruf "a" maupun
  kata acak) tidak tercatat selesai oleh situs. Step yang berisi dikte biasanya tidak bisa maju
  sebelum dikte dikerjakan, jadi step itu ikut dilewati.
- "Let's review" tanpa progress bar juga dilewati dan dicatat.
- Interact dan rekam suara ada handler-nya, tetapi belum terbukti tercatat selesai di situs asli.
  Kalau gagal, soalnya dilewati dan dicatat.
- Jenis soal yang belum dikenal membuat bot berhenti dengan screenshot. Bot tidak menebak.
- Tidak membuka atau membaca kunci jawaban (See Answer).
- Tidak ada penyamaran dan tidak ada bypass Cloudflare atau captcha. Verifikasi dilakukan manusia.
- Kalau login kedaluwarsa, bot berhenti. Login ulang di Chromium lalu jalankan lagi.
- Batas per jalan: 400 step, 3000 halaman, dan 20 kotak teks per halaman.
- Tidak ada jaminan nilai. Cek hasilnya di dashboard (unit yang belum "Completed!").

Pakai hanya di akun milikmu sendiri dan kalau sekolah atau guru mengizinkan.

## Cara pakai

Panduan pemasangan dan persiapan Chromium yang lebih lengkap ada di [PANDUAN.md](PANDUAN.md).
Ringkasnya:

Setup sekali (WSL/Linux):

```bash
cd ~/engdis-bot
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install chromium
```

Cara termudah, bot membuka Chromium sendiri:

```bash
.venv/bin/python bot.py --target real --buka
```

1. Chromium terbuka dengan profil `~/.engdis-chrome-profil` (sesi login tersimpan, mikrofon senyap).
2. Login, selesaikan verifikasi, lalu buka dashboard atau step yang mau dikerjakan.
3. Tekan Enter di terminal. Bot mulai bekerja.
4. Setelah selesai atau berhenti, baca `logs/bot.log` dan `logs/lewati_manual.txt`, lalu kerjakan
   manual yang dilewati, termasuk semua step Test.

Kalau Chromium sudah kamu buka sendiri dengan port debug:

```bash
.venv/bin/python bot.py --target real --attach http://127.0.0.1:9222
```

Uji kering (tidak menjawab apa pun, hanya mencatat rencana):

```bash
.venv/bin/python bot.py --target real --buka --hanya-baca
```

Latihan di halaman tiruan:

```bash
.venv/bin/python test_mock.py
.venv/bin/python bot.py --target mock --headed
```

### Windows (PowerShell, mode attach)

```powershell
cd $HOME\engdis-bot
$py = "$HOME\AppData\Local\Programs\Python\Python313\python.exe"
& $py -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$prof = "$HOME\chrome-tugas"
& $chrome --remote-debugging-port=9222 --user-data-dir=$prof https://ed.engdis.com
# login dan buka halaman soal secara manual
```

```powershell
cd $HOME\engdis-bot
.\.venv\Scripts\python bot.py --target real --attach http://127.0.0.1:9222
```

Tutup Chrome itu setelah selesai karena port debug tetap terbuka selama Chrome hidup.

## Dipakai di sekolah lain

Bot tidak terikat ke `https://ed.engdis.com/smktelkommlg#/login`. Selama situsnya `ed.engdis.com`
dan tampilannya sama:

- Mode `--attach`: buka alamat sekolahmu sendiri di Chromium port 9222, login manual, lalu
  jalankan bot. Bot mencari tab yang alamatnya memuat `ed.engdis.com`, jadi sekolah lain langsung
  cocok tanpa mengubah kode.
- Mode `--buka` dengan alamat lain: tambahkan `--url`.

  ```bash
  .venv/bin/python bot.py --target real --buka --url "https://ed.engdis.com/nama-sekolah#/"
  ```

  `--url` hanya menerima `https://ed.engdis.com/...`. Host lain, `http`, user:password, dan port
  ditolak.
- Domain atau platform lain tidak didukung, karena selector ditulis khusus untuk `ed.engdis.com`.
- Kalau sekolah lain punya tampilan atau jenis soal yang berbeda dan bot berhenti dengan "jenis soal
  tidak dikenal", rekam strukturnya dengan `ambil_html.py --pantau`, tambahkan handler, lalu uji di
  halaman tiruan sebelum dijalankan lagi.

## Merekam struktur halaman

```bash
.venv/bin/python ambil_html.py --target real --attach http://127.0.0.1:9222 --nama les --pantau
```

Perintah ini hanya membaca halaman (tanpa klik) dan menyimpan strukturnya ke `logs/`. Pindah soal
secara manual; tiap soal baru disimpan otomatis (maksimal 40). Ctrl+C untuk berhenti.
`belajar.py` merekam klik dan ketikan manual untuk dijadikan handler baru.

## Isi repo

- `bot.py`: titik masuk (argumen, membuka atau menempel ke Chromium).
- `pelajaran.py`: navigasi dan semua handler soal di situs asli.
- `tugas.py`, `login.py`: alur tugas dan login untuk halaman tiruan.
- `helpers.py`: logger, klik, tunggu elemen, screenshot saat gagal.
- `belajar.py`, `diagnosa.py`, `ambil_html.py`: alat merekam dan membaca struktur halaman.
- `mock.html`, `mock_real.html`, `mock_kursus.html`: halaman tiruan untuk uji.
- `test_mock.py`: uji otomatis. Harus lulus semua sebelum bot dijalankan di situs asli.
- `logs/`: log dan screenshot (tidak ikut git). `.env` juga tidak ikut git.

## Uji

```bash
.venv/bin/python test_mock.py
```

Jalankan di foreground, satu proses. Dua uji Ctrl+C gagal palsu kalau dijalankan dengan `&`.
