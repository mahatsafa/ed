# HANDOFF engdis-bot (tahap 2, worktree `tahap-2-elemen`)

Ditulis 2026-11-18, diperbarui saat tutup sesi 2026-11-19 (sesi ke-3: bot mulai menjawab soal di situs asli; mode belajar; handler dikte, bacaan, Reminder). Branch `worktree-tahap-2-elemen`. Kerja HANYA di worktree
`~/engdis-bot/.claude/worktrees/tahap-2-elemen/`; root `~/engdis-bot/` (tahap 1) jangan disentuh.
Python: `~/engdis-bot/.venv/bin/python` (venv hanya ada di root; dipakai untuk menjalankan saja).

## 1. Sudah dikerjakan dan terbukti

| Hal | Bukti |
|---|---|
| `diagnosa.py` (baca-saja): rekam per state/frame, mode `--pantau` | commit `9d4a72e`, `3727bf1` |
| Fase 2: `jalankan_pelajaran` mulai dari dashboard/area belajar, pilih unit, lesson, step lewat dropdown, Test/Quiz/Exam tidak disentuh | commit `5b98ce0` |
| Seluruh uji otomatis | `test_mock.py`: 55 LULUS, exit 0 (dijalankan sebelum commit `5b98ce0`) |
| Fase 3: dropdown kustom (`09343db`), pilihan ganda per pertanyaan (`72e3b40`), pencocokan + penjaga suara/isian teks (`8438701`), refactor `tunggu_stabil` tanpa sleep Python + `isi_seret` (`b67aaa5`) | `test_mock.py`: 61 LULUS, exit 0 (di tiruan saja) |
| `bot.py --buka`: membuka Chromium WSL (port 9222, profil `~/.engdis-chrome-profil`), login manual, Enter, lalu kerja | `f121e29`; uji di tiruan (headless) |
| Perbaikan dari uji situs asli: URL awal `smktelkommlg#/`, timeout area 45 dtk, step Test tanpa status = manual, `daftar_terbuka` pakai posisi atas, `buka_kunci_lesson`, mode `--hanya-baca` | `bdb2010`, `85b4576`, `7dfda14`, `901041f`, `00e3fde`, `8655352`; `test_mock.py`: 73 LULUS, exit 0 (tiruan saja) |
| Rekaman situs asli satu unit (28 tampilan) | `logs/diagnosa_20261117-204430/pantau_001..028` (logs/ tidak ikut git) |
| Sesi 3 (2026-11-19), semua di-push; `test_mock.py` 99 LULUS, exit 0 (tiruan/potongan HTML saja) | |
| Tutup daftar lewat overlay; unit yang kartunya berbalik dibuka lewat lesson pertama | `f82c28b` |
| Klik ikon rumah: batas tunggu 30 dtk (navigasi lambat) | `10f1788` |
| Halaman bacaan (artikel tanpa soal): cukup Next | `18cd6af` |
| Mode belajar (`belajar.py`): halaman tak dikenal -> jeda, pengguna mengerjakan sendiri, bot merekam aksi + HTML sebelum/sesudah ke `logs/belajar_*`, Enter, lanjut | `9e6b1a4` |
| Soal dikte (`prOpenEnded`): isi tiap textarea lalu Check; batas tunggu pindah lesson 45 dtk | `6351a90` |
| Jendela Reminder (kerjakan aktivitas N atau Continue/lewati, `lewat_step`); video: tunggu tombol putar | `46f281e` |
| Di situs asli bot SUDAH menjawab: pencocokan, cloze, dropdown (unit 4, lesson 7, step Practice) | log jalan 08:43-08:44 |

Temuan struktur situs asli (dari rekaman, bukan tebakan):
- Area belajar = halaman terpisah `/Runtime/learningArea.html` (BUKAN iframe, BUKAN route `#/`). Tanpa `frame_locator`.
- Dashboard `/smktelkommlg#/home`: kartu `.home__unitIW` (teks "Completed!" kalau selesai), tombol `a.layout__btnAction` Continue.
- Penanda selesai soal: `.learning__tasksNav_task--done`. Progres lesson/step di dropdown:
  `.progressBar__progress--done|inProgress|notStarted`.
- Header: `#learning__dropDownListTitleW_lessons|steps`, daftar `#learning__dropDownListW_lessons|steps`,
  item `.learning__dropDownList_item` (`--current` = aktif). Ikon rumah `#sitemenu__itemHome`.
- Nama step tidak seragam antar lesson (Explore/Practice/Test, Prepare/Explore/Practice, Interact 1).
- Layar intro step: `.learning__tasksNav_pager_intro.learning__tasksNav_task--current`.
- Next `a.tasksBtnext`, Check `#CheckAnswer` (li di toolbar bawah).
- Jenis soal terekam: pilihan ganda (`input.layout__radio`, `label.prMCQ__answerLabel`, beberapa
  pertanyaan per halaman, `name` unik per radio: `question-N_answer-M`); dropdown KUSTOM
  (`.prFITB__DDLOptionsW` > `.DDLOptions__selected` diklik -> `.DDLOptions__list` > `.DDLOptions__listItem`,
  BUKAN `<select>`); cloze seret (`.prCLZ__regContainer .dndZone`, bank `.prCLZ__wordsBankWrapper .dnditem`);
  pencocokan seret (`.prMT_T2T__*`, `.dndZone`, `.dnditem`); suara+pilihan (`.answersWrapper.mcq.webRtc`,
  `.lessonMultipleAnswer`); Start/percakapan (`.speakingInteractButtonWrapper`); video/audio (`.learning__RAMRButton--play`).

## 2. Keputusan pemilik akun (mengikat)
- Step **Test** (bernilai) dikerjakan pemilik akun sendiri; bot tidak boleh menyentuhnya.
- Jawaban salah tidak masalah; `--done` tetap bertambah. Tujuan: selesai, bukan benar.
- Tidak pernah menyentuh See Answer. Kelas hasil (`correct`, `--incorrect`, `checkResult`) JANGAN dibaca
  atau dipakai untuk mencoba ulang (itu sama dengan mengintip kunci).
- Urutan fase tetap: 2 (selesai) -> 3 -> 4. Tidak pakai jalur API.

## 3. Belum selesai / belum diuji
Terbukti di situs asli (dari log jalan 2026-11-19): pindah unit/lesson/step, pencocokan, cloze (seret), dropdown
kustom, perekaman mode belajar. Belum ada satu step pun yang terbukti selesai penuh.

Belum terbukti di situs asli (hanya lulus di tiruan):
- Handler dikte (`isi_teks_bebas`, jawaban "a"): apakah aktivitas dikte tercatat selesai setelah Check.
- Handler Reminder (`selesaikan_reminder`): pager nomor (`.learning__tasksNav_tasksW .learning__tasksNav_task`)
  bisa diklik; pencarian teks "Stay in this step" / "Continue" cocok dengan DOM asli; Continue melewati step
  tanpa efek samping. DOM jendela Reminder belum pernah terbaca (sudah tertutup saat dicek).
- Video: tombol putar `.learning__RAMRButton--play` muncul terlambat; bot kini menunggunya (maks 3 dtk).
  Belum dilihat jalan ulang di situs asli (kegagalan terakhir: unit 5 lesson 1 step Explore halaman 2).
- Pencocokan: setelah Check, tanda benar/salah muncul tetapi penanda selesai `.learning__tasksNav_task--done`
  tidak bertambah; penyebab belum diketahui (kelas hasil jawaban tidak boleh dibaca, jadi jangan diselidiki lewat itu).
- Jendela kartu kosakata (1/10) di step Explore lesson 7: pernah menghentikan bot; bentuknya sudah ada di
  rekaman layar tetapi handler belum ditulis. Mode belajar akan merekamnya kalau muncul lagi.
- Soal suara (webRtc) tetap berhenti; isian teks selain dikte tetap berhenti (gagal tertutup).
- Unit 9 lesson 1: step "5. Let's review" tanpa progress bar (mirip Test). KEPUTUSAN PEMILIK AKUN BELUM ADA:
  dikerjakan manual dan dilewati bot, atau dikerjakan bot? Sampai ada keputusan, bot berhenti di sana.
- Mode belajar: kalau halaman berpindah saat pengguna bekerja, perekam hilang (HTML sesudah tetap tersimpan).
- Fase 4: uji iteratif di situs asli; target 1 lesson penuh.
- Kredensial: ada di `.env` (di-ignore git). Password pernah tertulis di chat; sebaiknya diganti.
- Catatan operasional: jangan jalankan dua sesi/dua `test_mock.py` bersamaan di worktree yang sama (port
  9333/9444 bentrok, hasil uji jadi naik-turun); jangan menjalankan bot dan uji bersamaan.
  Di shell pemilik akun `ls` adalah alias ke `eza` (opsi `-t` berbeda): pakai `command ls`.
- `tunggu_stabil` polling di sisi halaman; `--pantau` di diagnosa/ambil_html masih memakai `wait_for_timeout`.

## 4. Commit terakhir dan blok yang belum dijalankan
Commit terakhir: `46f281e` (ditambah commit HANDOFF ini). Semua di-push ke origin (`mahatsafa/ed`);
tidak ada blok commit tertunda. Cek:

```bash
cd ~/engdis-bot/.claude/worktrees/tahap-2-elemen
git fetch -q && git status -sb | head -2   # harapan: tidak ada 'ahead'
```

## 5. Cek awal untuk sesi baru
```bash
cd ~/engdis-bot/.claude/worktrees/tahap-2-elemen
git status --short && git log --oneline -3
ps -eo args | grep -E "test_mock|bot.py" | grep -v grep | wc -l   # harapan: 0
~/engdis-bot/.venv/bin/python -u test_mock.py > logs/test_mock_terakhir.txt 2>&1   # ~10 menit: jalankan di latar belakang
grep -c LULUS logs/test_mock_terakhir.txt; grep -c GAGAL logs/test_mock_terakhir.txt   # harapan: 141 dan 0
```
Aturan yang berlaku: ikuti `~/.claude/CLAUDE.md`. Perubahan perilaku kode wajib disertai uji otomatis;
banyak file diubah atomik (skrip patch Python); commit jujur (tulis yang belum terbukti).
Alur kerja yang berhasil: pemilik akun menjalankan bot, menempel log + screenshot; saya baca
`logs/belajar_*_aksi.json` / DOM (baca saja lewat CDP port 9222), tulis handler + uji, commit, push.

## 6. Prompt pembuka sesi baru (simpan)
```
Lanjutkan proyek ~/engdis-bot di worktree .claude/worktrees/tahap-2-elemen/ (jangan sentuh root).
Baca HANDOFF.md lebih dulu. Sesi lalu: bot sudah menjawab pencocokan, cloze, dropdown di situs asli;
ditambah mode belajar (bot merekam saat saya mengerjakan halaman yang tak dikenal), handler dikte,
bacaan, jendela Reminder, soal seret (klasifikasi), menulis, audio/video sampai habis (test_mock 138 lulus,
commit d4687c0). Bot kini kujalankan sendiri di Chromium yang sudah login (`--attach http://127.0.0.1:9222`),
Lesson 1 dan 2 selesai, Lesson 3 Practice berhenti di soal suara. Baca HANDOFF.md bagian 7. Keputusan yang
menunggu: cara menangani soal suara (mikrofon); juga step "Let's review" unit 9 (tanpa progress bar). Aturan: Test dikerjakan manual oleh saya dan dilewati bot, tidak pernah
menyentuh See Answer atau membaca kelas hasil jawaban, jawaban salah tidak masalah, tanpa sleep tetap,
gagal = screenshot + log, keputusan ambigu: berhenti dan tanya. Jangan jalankan dua sesi bersamaan di
worktree ini. Commit tiap bagian selesai setelah test_mock lulus.
```

## 7. Pembaruan sesi 2026-11-19 (bot dijalankan sendiri di situs asli, ±12 jalan)
Cara jalan: `bot.py --target real --attach http://127.0.0.1:9222 > logs/jalan_real.txt` (Chromium sudah login di
port 9222). Tanpa terminal interaktif bot berhenti (gagal tertutup) di halaman yang tak dikenal.

Terbukti di situs asli (log + screenshot, bukan tebakan):
- Handler: video/audio diputar sampai habis; dropdown, cloze, pencocokan, pilihan ganda, menulis (TinyMCE, 14 kata),
  klasifikasi `prCl` (item dibagi ke kolom) semuanya `OK: tugas tercatat selesai`; Reminder bernomor, jamak,
  dan basi ditangani; Lesson 1 dan 2 selesai, step Test dilewati.
- Pelajaran dari situs: kartu Reminder ada di iframe `MsgPage.html` dan memuat belakangan (kartu sempat kosong);
  status daftar step terlambat diperbarui (±40 dtk) sedangkan penanda `--done` di pager andal; MCQ yang dijawab
  salah tetap dihitung selesai; audio `#syncAudioPlayer` dipakai ulang antar halaman dan TIDAK memicu `ended`
  (dipotong ±0,8 dtk sebelum akhir lalu dimuat ulang); meninggalkan step yang belum selesai memunculkan Reminder
  "complete all the activities" (Continue/Stay); halaman bacaan punya `button#sitemenu__openMenuBtn`.
- Jangan meninggalkan tab di tengah step atau dengan Reminder terbuka saat bot dijalankan (bot kini membersihkannya).

Belum terbukti di situs asli: handler `prTextToPic` (kata ke gambar) dan penanganan Reminder "all the activities"
di Next halaman terakhir; peringatan "tak terbukti selesai" untuk MCQ salah hanyalah penanda pager yang tak andal.

KEPUTUSAN MENUNGGU (pemilik akun): soal suara (`.answersWrapper.webRtc`, Lesson 3 Practice halaman 4/5).
Bukti: klik pilihan tak berpengaruh; tombol Start nonaktif; sesi Speech Recognition tak pernah terbentuk tanpa mikrofon.
- A (rekomendasi): dikerjakan manual oleh pemilik akun; bot berhenti di sana, lalu dilanjutkan.
- B: bot melewati (Continue) dan menerima step tidak pernah `done`.
- C: mikrofon virtual (flag Chromium + file audio ucapan); ketergantungan baru, perlu persetujuan.
Posisi terakhir: Lesson 3, Step 2 Practice, halaman 4/5 (soal suara); Lesson 1 dan 2 sudah done.

### 7b. Tambahan akhir sesi 2026-11-19
Selesai sejak 7: soal suara (webRtc) = cukup direkam (`rekam_suara`: tunggu Start aktif, klik, tunggu "Try again";
situs merekam otomatis ±8 dtk; keputusan pemilik akun: isi ucapan tak dinilai). Mikrofon laptop terlihat di Chromium
(izin granted; perangkat Default dan RDP Source). Lesson 3 Practice dianggap selesai oleh situs.

MASALAH TERBUKA 1 (perlu tindakan pemilik akun): audio keluaran Chromium macet global setelah sesi mikrofon.
Bukti: AudioContext di tab kosong maju 0,000 dtk per 1 dtk; /mnt/wslg/pulseaudio.log penuh
"rdp-source: q overrun, queuing locally"; di Lesson 4 Prepare `#syncAudioPlayer` paused=false tetapi currentTime=0
(bot gagal di `video_terputar`). Percobaan mematikan proses AudioService Chromium ditolak pemeriksa izin; cadangan:
`wsl --shutdown` lalu buka Chromium lagi (login mungkin diulang). Uji pemulihan: jam AudioContext harus maju ±1 per dtk.
Kalau terulang tiap kali soal suara: pertimbangkan mematikan keluaran audio Chromium (flag di bot.py buka_chrome) agar
jam media tak bergantung pada perangkat audio; perlu persetujuan pemilik akun (mengubah cara Chromium dibuka).

MASALAH TERBUKA 2: step "Interact" (dialog peran) belum punya handler. Struktur (dari rekaman): `.speakingInteract`,
`a.chooseCaracterArrow` kiri/kanan untuk memilih karakter, `.speakingInteractPanelsWrapper a.button.continue` (Start,
nonaktif sampai karakter dipilih/sesi siap), `.recordingPanelSentence` (kalimat bernomor, `.statusIcon`), tombol
`startAgain` (Restart). Bot sekarang berhenti di sini (gagal tertutup); langkah berikut: amati alurnya saat audio
berfungsi (klik panah, Start, tunggu semua kalimat selesai) lalu tulis handler + uji. Reminder aktivitas 1 muncul
bila dilewati.

Posisi terakhir: Lesson 3 selesai sampai Practice; Step 3 Interact 1 belum; Lesson 4 Prepare menunggu audio pulih.
Commit terakhir di kode: lihat `git log -3`.

## 7c. Pembaruan sesi 2026-11-23/24 (audio, mikrofon virtual, media di ujung)
Terbukti (log + screenshot, bukan tebakan):
- Audio Chromium macet setiap sesi mikrofon ASLI aktif (log `rdp-source: q overrun`, jam AudioContext 0 dtk).
  Pemulihan: matikan proses AudioService atau buka ulang Chromium. Mikrofon asli + keluaran audio tidak bisa dipakai bersamaan.
- Solusi yang jalan: mikrofon virtual senyap. File hening `~/.engdis-hening.wav` (60 dtk, dibuat dengan modul wave) dan
  skrip `buka_chr_mik_senyap.sh` (flag `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream
  --use-file-for-fake-audio-capture`). Dengan ini jam audio normal (2,009 dtk per 2 dtk). Flag ini BELUM masuk `bot.py`
  (mengubah cara Chromium dibuka, menunggu persetujuan pemilik akun). `--disable-audio-output` DITOLAK: mikrofon ikut hilang.
- Chromium yang dibuka dari proses latar belakang tanpa DISPLAY tidak tampil; skrip di atas menyetel DISPLAY/WAYLAND_DISPLAY.
- Bot bisa dijalankan tanpa terminal pemilik akun lewat pseudo-terminal: `tail -f fifo | script -qfc "python bot.py ..."`;
  Enter diberikan dengan menulis baris kosong ke fifo (mode belajar tetap aktif).
- Lesson 4 Practice selesai dikerjakan bot. Perbaikan `putar_video` (commit 4bdb7a3): media paused <= 1 dtk dari akhir
  dan Play tak memulainya dalam 5 dtk -> peringatan lalu lanjut. Terbukti di Unit 6 Lesson 1 Interview Practice halaman 44
  (audio `b2lrine.mp3` dipakai ulang dari halaman 43; Play situs melompat ke posisi tersimpan 69,3 dtk, rewind currentTime ditimpa).
- Sidik jari: test_mock 142 LULUS, 0 GAGAL (jalankan dengan SIGINT default: `perl -e '$SIG{INT}="DEFAULT"; exec @ARGV' python -u test_mock.py`;
  proses latar belakang biasa membuat 2 uji Ctrl+C gagal palsu). Commit terakhir kode: 4bdb7a3.

Belum selesai / belum terbukti:
- Interact 1 (Lesson 3 Step 3): handler belum ada. Teramati: Start aktif setelah klik gambar karakter dan kalimat peran;
  setelah Start muncul "Prepare to speak..." dan kalimat 1 (suara komputer) aktif; alur selesai belum teramati
  (dulu terhenti karena audio macet). Selektor Start di halaman ini: `.speakingInteractPanelsWrapper a.button.continue`
  (BUKAN SEL["start"]). Ulangi pengamatan dengan mikrofon virtual senyap.
- Lesson 2 "Do It!" Step 1 Explore: halaman dengan 7 zona seret tanpa handler (bot berhenti, screenshot `*_elemen_belum_didukung.png`).
- Lesson 5 Practice: banyak peringatan "Tugas TIDAK terbukti selesai setelah Check Answer"; belum diperiksa.
- Apakah situs menghitung Interview Practice halaman 44 selesai setelah dilewati: belum terbukti.
- Step Test: tetap dikerjakan manual oleh pemilik akun (permintaan agar bot mengerjakan Test dengan nilai tinggi ditolak).
- Keputusan menunggu: masukkan flag mikrofon virtual ke `buka_chrome` di bot.py? Step "Let's review" unit 9.
- Password akun pernah tertulis di chat (baris 71); sebaiknya diganti.

Cek awal sesi baru:
```bash
cd ~/engdis-bot/.claude/worktrees/tahap-2-elemen
git fetch -q && git status -sb | head -2
ps -eo args | grep -E "[b]ot.py|[t]est_mock" | wc -l
```
Harapan: tidak ada "ahead", 0 proses. Chromium bot (port 9222) mungkin masih hidup; login bisa habis semalam.

## 7d. Pembaruan 2026-11-28 (penyederhanaan jalan)
- Keputusan Bima: tetap Python (tanpa rombak/Rust); jalur API ala BossNz tidak dipakai (§2). Flag mikrofon senyap DISETUJUI.
- Commit 7f26059: `bot.py --buka` memakai mikrofon virtual senyap + env WSLg; `buka_chr_mik_senyap.sh` dihapus.
  test_mock 145 LULUS, 0 GAGAL (3 uji baru: getUserMedia tanpa dialog, WAV dibuat otomatis, WAV rusak ditolak).
- `jalan.sh`: satu perintah `./jalan.sh` (= bot.py --target real --buka, log ke logs/jalan_real.txt).
- Sengaja TANPA handler baru untuk 7 zona seret Lesson 2 dan Interact 1: halaman tak dikenal -> mode manual (bot merekam).
- BELUM terbukti: jam audio normal di situs asli lewat jalur `--buka` baru; perilaku bot di Interact 1 dan peringatan Lesson 5.
- Langkah berikut: tutup Chromium lama di 9222, jalankan `./jalan.sh`, login, Enter; baca logs/jalan_real.txt.

## 7e. Tutup sesi 2026-11-29 (perbaikan dari review log jalan panjang)
Bukti: run situs asli 2026-11-28 (196 halaman, logs/jalan_real.txt, kode LAMA): tugas tercatat 115, tidak terbukti 23.
Per tipe: dikte (isian teks) 0 dari 10 tercatat; tipe lain hampir semua tercatat. Bot berhenti di halaman tak dikenal:
53 dikte, 74 urut kalimat 6 zona seret, 91 (belum dilihat), 162 "Fill in the blanks"+dropdown, 174/176/177 checkbox, 190 (belum dilihat).
Run berakhir 2026-11-29 10:15: Enter ditekan di halaman 190 tanpa aksi -> "Next tidak mengubah halaman" -> error
"Daftar lessons kosong atau status progres tak terbaca" (screenshot + HTML daftar lessons di logs/).

Commit sesi ini (semua di-push; test_mock 150 LULUS, 0 GAGAL, run bersih penuh):
- 7f26059 mik senyap bawaan `--buka`; c37b3dc `jalan.sh`
- 5be0063 video <video> cukup DETIK_VIDEO=5 detik (audio tetap sampai habis)
- 33b5b66 dropdown berinstruksi "Fill in the blanks" tidak ditolak
- 4b0e61b checkbox jenis A (`input.lessonMultipleCheck`, "select the sentences"): centang opsi pertama
- ea419c8 dikte: putar tiap speaker sampai selesai sebelum mengisi (EKSPERIMEN)
- 2ca84c2 checkbox jenis B (`input.layout__checkbox` di `.prMCQ__qaSet`) lewat `pilih_radio`; yang sudah tercentang tidak diklik lagi

BELUM terbukti di situs asli (semua perbaikan di atas belum pernah dijalankan; run tadi memakai kode lama):
- video 5 detik dihitung selesai oleh situs (catatan lama: progres hanya dihitung bila sampai habis)
- klik label checkbox jenis A dan B berhasil dan tugas tercatat
- dikte tercatat selesai setelah speaker diputar; kalau tetap "TIDAK terbukti", dugaan salah -> jadikan dikte manual
- 5 Reminder "complete activities 2 and 3" (step dilewati) diduga akibat dikte; belum terbukti
Belum dikerjakan: urut kalimat 6 zona seret (pola isi_seret bisa dipakai ulang), halaman 91 dan 190 (lihat screenshot
*_jenis_soal_tidak_dikenal.png), Interact 1, soal suara "tidak terbukti tercatat" (7 kali di run), peringatan log video 5 detik.
Dilarang/diputuskan: jalur API (ala repo BossNz, memalsukan progres/nilai Test) DITOLAK; Test manual; tidak membaca kunci/kelas hasil.
Catatan: jangan jalankan dua test_mock sekaligus (port 9333/9444); `pgrep -f test_mock` mencocokkan shell pembungkus sendiri.

Cek awal sesi baru:
```bash
cd ~/engdis-bot/.claude/worktrees/tahap-2-elemen
git fetch -q && git status -sb | head -2
git log --oneline -1
ps -eo args | grep -E "[b]ot.py|[t]est_mock" | wc -l
```
Harapan: tidak ada "ahead", commit teratas 2ca84c2 (atau HANDOFF-nya), 0 proses.
Prompt pembuka: lihat bagian 8 di bawah.

## 7f. Pembaruan 2026-11-29 (sesi lanjutan, sebelum run)
- Temuan: halaman 91 dan 190 sama-sama Interact 1 (pilih karakter + Start). Rekaman halaman 91: klik a.chooseCaracterArrow
  lalu a.button.continue; penanda selesai naik 0 -> 1.
- 474a9b9: handler `kerjakan_interact` (klik panah + Start mik senyap; tidak tercatat dalam 180 dtk -> berhenti, manual).
  4 uji baru. BELUM terbukti di situs asli: apakah mik senyap cukup agar tercatat.
- Commit video: WARNING "Video dihentikan di 5 detik" bila tidak selesai sungguhan (log saja). 2 uji baru.
- test_mock: 156 LULUS, 0 GAGAL (jalankan dengan ~/engdis-bot/.venv/bin/python; python3 sistem tak punya dotenv).
- Urutan bagian 8 digeser (Interact + log video dikerjakan sebelum run) supaya satu run membuktikan semuanya.
- Belum: run situs asli, urut kalimat 6 zona seret (halaman 74), nasib dikte, soal suara "tidak terbukti".

## 7g. Hasil run situs asli 2026-11-29 (run ke-4, logs/jalan_real.txt) + temuan
Terbukti (baris log):
- Interact (halaman 20, 14:56:35): `OK: tugas tercatat selesai` ~0,7 dtk setelah Start dengan mik senyap (474a9b9).
- Warning video 5 detik muncul berulang di run ke-3 (c4a056e).
- Step "Let's review" tanpa progress bar tidak lagi menghentikan bot (91b1796); memori selesai 16 percobaan (4b3e96f);
  putar_video melewati halaman Interact (95ecf80).
- Handler urutan kalimat 370ff41: test_mock 163 LULUS, 0 GAGAL. BELUM terbukti di situs asli (uji CDP manual:
  Check tanpa mengubah urutan = X, tidak tercatat).
Temuan baru (dari pembacaan log, belum dikoreksi di kode):
- Run ke-4: 2 OK, 16 "TIDAK terbukti". `cek_jawaban` hanya menunggu jumlah `.learning__tasksNav_task--done` bertambah;
  tugas yang sudah `--done` dari run lama tidak bisa menambah -> peringatan palsu (rekaman HTML memuat 22x
  `--current --done`). Reminder hanya menunjuk aktivitas 2 dan 3 (dikte), tidak pernah pencocokan/dropdown/isian kata.
- Dikte (halaman "isian teks", lesson 6 Relationships dan 6 Work) tetap tidak tercatat -> loop Reminder lalu Continue.
  Sesuai keputusan di bagian 8: dikte dijadikan manual.
Langkah berikut: B (cek tugas sudah selesai bukan peringatan), C (dikte manual), D (urutan kalimat: seret sungguhan),
lalu run ke-5. Setiap langkah satu commit, test_mock penuh lulus dulu.

## 7h. Run ke-5 (2026-11-29 22:00, HEAD 57a54ce, mode --attach, logs/jalan_real.txt; run ke-4 dicadangkan di logs/jalan_real_run4.txt)
Commit sesi ini: 86beb2e (cek_jawaban: tugas sudah --done bukan peringatan), 04d469b (dikte manual), 57a54ce (urutan kalimat: seret
kalimat pertama ke zona terakhir). test_mock 166 LULUS, 0 GAGAL.
Terbukti di situs asli (log): halaman 2 unit 7 lesson 1 (pencocokan) -> "Tugas halaman ini sudah tercatat selesai sebelumnya"
(B bekerja, tanpa peringatan palsu); halaman 3 (dikte) -> bot berhenti "Dikte ... kerjakan manual" (C bekerja, tanpa loop Reminder).
BELUM terbukti: urutan kalimat (D) karena run berhenti di dikte sebelum sampai unit 9; apakah Dragula situs menerima seret itu.
Catatan: tanpa terminal, bot berhenti di dikte dan tidak bisa lanjut sendiri. Keputusan menunggu Bima: lewati dikte otomatis
(Next, step tak done) atau Bima mengerjakan dikte manual lalu menekan Enter di terminal.
Langkah berikut: Bima menjalankan ./jalan.sh di terminal sendiri, kerjakan dikte manual, Enter; baca log dari unit 9 lesson 4 step 5.

## 8. Prompt pembuka sesi baru (simpan)
Lanjutkan proyek ~/engdis-bot di worktree .claude/worktrees/tahap-2-elemen/ (jangan sentuh root). Baca HANDOFF.md bagian 7g dan 7h.
Sesi lalu: cek_jawaban tidak lagi memberi peringatan palsu untuk tugas yang sudah selesai (86beb2e), dikte jadi manual (04d469b),
urutan kalimat menyeret kalimat pertama ke akhir (57a54ce, belum terbukti di situs asli). Saya akan menjalankan ./jalan.sh, mengerjakan
dikte manual, lalu Enter. Setelah itu baca logs/jalan_real.txt dari unit 9 lesson 4 step 5 dan buktikan urutan kalimat (OK vs TIDAK
terbukti, dengan baris log). Keputusan menunggu: lewati dikte otomatis atau tetap manual. Aturan: Test manual, tanpa jalur API,
tidak membaca See Answer atau kelas hasil, gagal tertutup = screenshot + log, keputusan besar: tanya, test_mock (.venv/bin/python,
satu saja, SIGINT default) harus lulus penuh sebelum commit.
