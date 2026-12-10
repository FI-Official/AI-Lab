# AI Lab

Lab AI pribadi yang jalan lokal di Termux (atau PC apa pun). Antarmukanya web hitam-putih. Kamu menambahkan API key dari provider mana saja, lalu menguji teks, gambar, dan suara.

Server hanya memakai Node.js bawaan, tanpa `npm install`. API key disimpan di server lokal dan tidak pernah dikirim ke browser.

## Instal di Termux

```sh
pkg update
pkg install nodejs unzip
termux-setup-storage            # izinkan akses penyimpanan (sekali saja)
cd ~
unzip ~/storage/downloads/ai-lab.zip
cd ai-lab
sh start.sh                     # atau: node server.js
```

Buka browser HP ke **http://localhost:8787**. Pakai `localhost`, jangan alamat IP, karena mikrofon hanya jalan di `localhost`.

Supaya Android tidak mematikan Termux saat layar mati, `start.sh` memanggil `termux-wake-lock` bila tersedia. Ubah port dengan `PORT=9000 sh start.sh`.

## Pemakaian pertama

1. Buka **Pengaturan > Provider > Tambah provider**, lalu pilih dari daftar (Gemini, OpenRouter, Groq, Cerebras, NVIDIA NIM, LLM7, Mistral, Hugging Face, OpenAI, Anthropic, dan lainnya). Daftar dikelompokkan: yang punya tier gratis dan yang berbayar. Provider apa pun yang kompatibel OpenAI bisa lewat **Lainnya**.
2. Tempel API key, lalu tekan **Ambil daftar model**. Kalau tombol itu berhasil, koneksi dan key sudah benar.
3. Di bagian **Model yang dipakai** (di bawah tombol itu), centang model yang ingin kamu pakai. Model yang tidak dicentang tidak muncul di chat. Model baru dari API otomatis nonaktif, kecuali satu model teks pertama.
4. Tutup Pengaturan, pilih model lewat tombol model di kolom pesan, lalu mulai chat.

Semua perubahan di Pengaturan tersimpan otomatis.

## Fitur

- **Provider apa pun.** Tiga jenis adapter: *Kompatibel OpenAI* (mencakup hampir semua provider, termasuk Ollama dan LM Studio), *Anthropic*, dan *Google Gemini*. Provider baru cukup Base URL + API key + nama model.
- **Pemilih model.** Tombol model di kolom pesan (di sebelah tombol Kepribadian) membuka kotak kecil di atasnya. Model dikelompokkan per provider dan bisa dicari. Hanya model **teks** (termasuk vision dan berpikir) yang dicentang di Pengaturan > Provider yang tampil; ikon pengaturan di tiap provider membuka daftar centangnya (ada filter Berpikir dan Vision serta tombol "Hanya yang gratis", keduanya memakai hasil Scan). Model gambar dan suara tidak bisa masuk ke pemilih chat; keduanya dipilih di Pengaturan > Media. Satu klik langsung memakai model. Nama model teks yang tidak ada di daftar bisa diketik di kolom cari.
- **Scan model (label gratis/berbayar/terbatas dan kemampuan).** Label tidak lagi ditebak dari nama atau data API. Di Pengaturan > Provider > pilih provider > **Scan model**: SEMUA model provider diuji satu per satu, otomatis, dengan panggilan sekecil mungkin (bisa dihentikan). Cara uji per jenis: *teks* (soal hitung singkat, jawaban maks 64 token; sekaligus mendeteksi **Berpikir** dari penalaran yang dikirim model), *Vision* (gambar milikmu dari folder `scan/`), *Dokumen* (`scan/dokumen.pdf` milikmu, atau PDF kecil buatan), *buat gambar* (prompt contoh, 1 gambar), *Teks → Suara* (kata "Hello"), *Suara → Teks* (suara milikmu dari folder `scan/`). **Taruh `gambar.png|jpg|webp` dan `suara.mp3|wav|m4a|ogg` di folder `scan/`** (lihat `scan/README.txt`); tanpa gambar, Vision tidak diuji; tanpa suara, model speech-to-text dilewati. Hasil tersimpan di model sehingga cukup sekali; tekan lagi untuk scan ulang. Label: kemampuan (*Teks, Berpikir, Vision, File, Buat gambar, Suara → Teks, Teks → Suara*) dan **Gratis / Terbatas / Berbayar**. Berbayar = provider menolak karena saldo/paket (402, limit 0, dll.) atau melaporkan biaya (usage.cost) lebih dari 0. Gratis = panggilan berhasil tanpa biaya. Terbatas = provider menandai gratis-berbatas (mis. OpenRouter :free) atau menolak karena batas pemakaian. Model yang gagal diuji (saldo, akses, ditolak) dilabeli Berbayar; uji manual lagi setelah membayar. Model yang belum discan berlabel *Belum discan*. Daftar model di halaman provider punya filter Buat gambar / Suara → Teks / Teks → Suara untuk melihat hasil model non-teks.
- **Teks.** Streaming, tombol Stop, buat ulang jawaban, edit pesan, panel "proses berpikir" untuk model penalaran, jumlah token dan waktu per jawaban.
- **Chat langsung dan kode berwarna.** Jawaban yang berisi pikiran atau kode tampil sebagai kartu proses: status berjalan ("Berpikir…", "Menulis kode python · 12 baris…") dengan hitungan detik. Klik kartu untuk melihat pikiran dan kode yang sedang dibuat. Setelah selesai, kartu berubah jadi "Proses selesai" (berisi langkah dan durasi), lalu jawaban penuh tampil. Blok kode diwarnai per bahasa (Python, JavaScript/TypeScript, HTML/XML, CSS, JSON, Bash, SQL, dan bahasa bergaya C lainnya) dengan titik warna di kepala blok. Pesan biasa tanpa kode tetap tampil langsung.
- **Proses tetap jalan walau browser ditutup.** Setiap permintaan ke AI (teks maupun gambar) dijalankan oleh server, bukan oleh tab browser. Anda boleh menutup tab, menutup browser dari recent apps, mematikan layar, atau pindah ke chat lain: server tetap menunggu jawaban dan menyimpannya ke riwayat chat. Saat Anda membuka lagi, jawabannya sudah ada, atau tampilan langsung tersambung kembali kalau masih berjalan. Chat yang masih diproses diberi titik berdenyut di daftar riwayat. Tombol Hentikan menghentikan prosesnya di server. Syaratnya Termux tetap hidup (`start.sh` memakai `termux-wake-lock`); kalau Android mematikan Termux atau server dimulai ulang, proses yang belum selesai hilang dan pesannya ditandai terhenti.
- **Playground uji model.** Di Pengaturan > Provider > Model yang dipakai, tombol ▶ di tiap model (atau "Uji model lain" untuk nama yang tidak ada di daftar) membuka kotak uji: mengirim satu pesan kecil lalu menampilkan apakah model berfungsi, waktu balasan, jumlah token, dan alasan gagal dalam bahasa biasa (saldo habis, tidak ada kuota gratis, batas pemakaian, key salah, model tidak ditemukan, bukan model chat). Bila berhasil, ada tombol "Tambahkan ke pilihan chat". Hasil uji terakhir tampil sebagai penanda di daftar model. Uji memakai kuota atau saldo sesuai paket Anda, dan hanya membuktikan model bisa dipanggil sekarang, bukan berapa tagihannya.
- **Incode (ruang kerja coding di Termux).** Tombol **Incode** di sidebar membuka ruang kerja khusus, bukan ruang chat. Klik **Incode** (di bawah "Chat baru"), lalu tambahkan proyek: cukup isi nama proyek, **tanpa spasi** (spasi otomatis jadi minus) karena nama itu menjadi folder `~/project/<nama-project>` di Termux. Kalau folder belum ada, kamu diminta izin lebih dulu bila izin Menulis = Tanyakan (Izinkan: langsung dibuat; Mati: ditolak). Tampilannya seperti chat AI biasa di kiri; panel kanan bisa berganti **Berkas** (pohon folder; buat, buka, hapus), **Kode** (isi berkas dalam tab, bisa diedit, tombol Simpan atau Ctrl+S, titik kuning = belum disimpan; berkas terakhir yang AI tulis otomatis terbuka di sini), dan **Pratinjau** (halaman HTML/CSS/JS proyek tampil langsung). **AI hanya mengetahui perubahanmu setelah kamu menyimpan**: server mencatat berkas yang kamu simpan, buat, atau hapus, lalu memberikannya ke AI pada perintah berikutnya. Bila kamu mengirim perintah saat masih ada berkas belum disimpan, muncul pilihan *Simpan lalu kirim*, *Kirim tanpa simpan* (AI diberi tahu berkas apa yang belum disimpan), atau *Batal*. AI bisa melihat folder, membaca, mencari, membuat dan mengubah berkas, menjalankan perintah terminal, dan memeriksa semua paket dan alat Termux. Izin ada tiga kelompok, masing-masing **Tanyakan / Izinkan / Mati** (Pengaturan > Incode): *Membaca*, *Menulis*, *Terminal*; bawaannya Tanyakan, jadi tiap aksi menunggu tombol Izinkan atau Tolak di panel AI (kartu izin tetap muncul walau halaman dimuat ulang). Pilih 1 sampai 3 model coding; model pertama dipakai lebih dulu. Bila sebuah model gagal, apa pun sebabnya (kuota atau saldo habis, batas pemakaian, provider error atau tidak merespons, respons kosong, key ditolak), Incode otomatis pindah ke model terbaik untuk coding dan desain UI/UX di antara sisanya dan menandainya di chat. "Terbaik" ditentukan dari nama model (heuristik), bukan benchmark. Berjalan di server, jadi tetap lanjut walau tab ditutup. **Pengetahuan bawaan, instruksi khusus, mode Rencana:** setiap giliran AI Incode otomatis tahu ia berada di Termux di Android (jalur `$PREFIX`, `pkg`, tanpa root/sudo, bionic dan aarch64, batas port, pratinjau tersandbox) beserta gambaran perangkat nyata (versi Android, arsitektur, alat yang terpasang atau belum), tanpa perlu kamu sebut. Instruksi tambahan per proyek: ketuk ⋯ pada proyek > **Instruksi khusus** (maks 4000 karakter; ikon pensil di ruang kerja juga membukanya). Tombol **Rencana** di kolom perintah (diketuk saat kolom kosong, AI langsung meneliti proyek dan menawarkan pilihan apa yang dikerjakan; tiap pertanyaan punya opsi "Lainnya, tulis sendiri" dan kolom instruksi tambahan): AI hanya membaca (menulis dan perintah ditolak, membaca tanpa kartu izin), meneliti proyek, lalu menyajikan rencana dan pertanyaan berpilihan (pilihan yang disarankan sudah terpilih). Tekan **Setujui dan kerjakan** dan semuanya langsung dikerjakan, atau **Minta rencana lain** untuk merevisi (Rencana hanya berlaku untuk satu giliran: setelah rencana terkirim tombolnya mati sendiri, jadi pesan berikutnya langsung boleh menulis; bila ada berkas yang gagal ditulis, AI tidak lagi bisa mengaku sudah mengubahnya, karena jawaban akhir diberi peringatan dari catatan alat). **Perintah terminal:** AI membaca kode keluar (`exit N`) dan seluruh keluaran tiap perintah; di kartu, perintah yang gagal tampil merah dengan exit code-nya. Bila perintah gagal, muncul kartu **Perbaiki error?** (Izinkan/Tolak) sebelum AI memperbaikinya; satu izin berlaku untuk 3 kegagalan berikutnya, dan bila ditolak AI berhenti dan menjelaskan masalahnya (mode terminal Izinkan = AI memperbaiki sendiri). **Memasang paket** (`pkg`/`apt`/`pip`/`npm`/…) selalu meminta izin, bahkan di mode Izinkan; `pkg`/`apt` otomatis diberi `-y`. Proses yang macet dimatikan beserta anak prosesnya: batas waktu 120 dtk (bisa sampai 600; pemasangan paket 600), atau 45 dtk tanpa keluaran. Server yang sudah siap (mis. `Listening on http://localhost:3000`) dilepas ke latar belakang dan tetap hidup sampai AI Lab dihentikan. Folder `data/` milik AI Lab (berisi API key) selalu terlarang, dan Incode hanya aktif bila server mendengarkan `127.0.0.1`. Menghapus proyek hanya mencabutnya dari daftar; berkas di disk tidak dihapus.
- **Provider gratis lebih tahan gagal.** Semua panggilan model (chat biasa dan Incode) sekarang: berhenti dengan pesan jelas bila provider tidak mengirim data 120 detik (sebelumnya menggantung selamanya), mengenali error yang dikirim di dalam respons 200 atau di awal stream, menganggap jawaban kosong sebagai kegagalan (bukan "sukses"), mengulang otomatis (hingga 2 kali, dengan jeda) untuk batas sementara seperti HTTP 429/503 dan jaringan putus selama belum ada teks yang tampil, serta, khusus Incode, berpindah model bila sebuah model hanya menjanjikan langkah ("saya akan melihat…") tanpa pernah memanggil alat, dan label pindah model menyebut provider bila nama modelnya sama. Timeout tidak diulang (langsung pindah model). Panggilan juga mengulang tanpa role `system` (digabung ke pesan pengguna) bila model menolaknya (mis. Gemma). Kuota harian yang habis tidak diulang.
- **Media.** Pengaturan > Media: pilih provider, lalu pilih model dari daftarnya untuk buat gambar, teks ke suara, dan suara ke teks (hanya model yang cocok yang ditawarkan, atau ketik sendiri).
- **Gambar.** Kirim gambar ke model (lampiran, tempel, atau seret). Buat gambar lewat tombol gambar di kotak pesan (OpenAI `images`, Imagen, atau model gambar Gemini).
- **Suara.** Tombol mikrofon (di sebelah tombol kirim) merekam lalu mentranskripsi lewat provider pilihanmu. Tombol speaker membacakan jawaban lewat TTS provider atau suara bawaan browser. Ada opsi kirim otomatis dan bacakan otomatis.
- **Lampiran lain.** Berkas teks/kode disisipkan ke prompt. PDF dan audio dikirim ke provider yang mendukungnya (Gemini, Anthropic untuk PDF, OpenAI untuk PDF dan audio).
- **Kepribadian.** Beberapa prompt sistem yang bisa kamu buat dan ubah di Pengaturan, lalu pilih per chat lewat kolom pesan.
- **Memory.** Tiga mode: *Mati*, *Manual* (hanya catatan yang kamu tulis), dan *Auto* (AI mencatat fakta baru, memperbarui catatan yang usang, dan melewati pesan sangat pendek; model pencatat dipilih dari daftar provider + model). Hanya 40 catatan terbaru yang dikirim ke AI agar hemat token. Memory chat biasa dan memory Incode terpisah: tiap proyek punya catatan sendiri (ikon catatan di ruang kerja) dan memilih *Hanya proyek ini* atau *Proyek + memory umum*.
- **Logo model.** Logo resmi tidak disertakan. Taruh berkas logo di folder `logo/` (mis. `openai.svg`, `chatgpt.png`, `gemini.png`, `claude.webp`; daftar nama ada di `logo/README.txt`) dan muat ulang. Tanpa berkas, tampil huruf pertama. Logo tampil di kotak putih, jadi pakai versi berwarna atau gelap.
- **Pengaturan gaya ponsel.** Menu utama (Provider, Kepribadian, Memory, Parameter, Media, Data), tiap menu membuka halamannya dengan tombol kembali.
- **Parameter.** Temperature, top P, maks token, batas riwayat, streaming on/off.
- **Riwayat.** Disimpan di disk, bisa dicari (judul dan isi), diganti nama, dihapus, dan diekspor ke Markdown.
- **Output rapi.** Markdown lengkap (tabel, daftar, kutipan, task list), blok kode dengan tombol salin dan highlight abu-abu. Semua HTML dari AI disaring, jadi aman.

## Tips

- **Provider yang tidak standar.** Di Provider > Lanjutan ada *Header tambahan* dan *Body tambahan* (JSON) yang digabung ke setiap permintaan. Contoh: `{"reasoning_effort":"high"}`, atau `{"stream_options":null}` untuk membuang field bawaan. Dengan ini model dan provider baru bisa dipakai tanpa mengubah kode.
- **Ollama di PC yang sama jaringan.** Base URL `http://IP-PC:11434/v1`, API key kosong.
- **Model tidak bisa diambil daftarnya.** Ketik nama modelnya langsung di kolom cari pemilih model.
- **Cadangan.** Salin folder `data/`. Isinya `config.json` (termasuk API key, jangan dibagikan) dan `chats/`.

## Keamanan

Server hanya mendengarkan `127.0.0.1` dan menolak permintaan dari halaman web lain (cek Host dan Origin). Kalau kamu membukanya ke jaringan dengan `HOST=0.0.0.0`, **tidak ada login**: siapa pun di jaringan itu bisa memakai API key-mu. Jangan lakukan itu di WiFi umum.

## Batasan yang diketahui

- **Incode punya kuasa penuh atas akun Termux-mu bila izin Izinkan.** Larangan folder `data/` hanya melindungi data AI Lab ini; berkas lain di perangkat (mis. `~/.ssh`, data aplikasi lain) tetap terjangkau, dan pemeriksaan perintah hanya mencari path `data/` di teks perintah sehingga bisa dikelabui. Biarkan izin Terminal dan Menulis di **Tanyakan** dan baca perintahnya sebelum menekan Izinkan.
- Pemilihan model pengganti Incode hanya menebak dari nama model; model yang lemah bisa tidak patuh pada format alat (berbasis teks supaya jalan di provider mana pun).
- Editor Incode hanya untuk berkas teks sampai 1 MB (berkas di atas 200 KB tanpa warna sintaks); satu proyek tidak melacak versi (pakai git bila perlu). Pohon berkas melewati `node_modules`, `.git`, dan `__pycache__`.
- Perintah Incode yang melewati batas waktu dimatikan beserta seluruh proses anaknya; hanya server yang sudah siap yang sengaja dilepas ke latar.
- Format alat Incode berbasis teks (`<tool>…</tool>`): berkas yang isinya memuat tulisan `</tool>` persis tidak bisa ditulis lewat `write_file` (terpotong di tulisan itu). Buat lewat terminal atau editor.
- Bila model memotong jawabannya di tengah `write_file` (batas keluaran provider kecil, umum di provider gratis), blok itu tidak dijalankan dan model diminta memakai `edit_file` kecil-kecil. Naikkan **Maks token jawaban** di Pengaturan > Parameter bila provider mengizinkan.

- Provider yang API-nya bukan salah satu dari tiga format di atas (mis. ElevenLabs untuk suara) belum didukung. Menambahkannya berarti menambah satu objek di `A` pada `server.js`.
- Scan tidak bisa membuktikan "gratis" bila provider tidak melaporkan biaya: di provider campuran (mis. akun OpenRouter berkredit) model berbayar yang berhasil dipanggil bisa tampil "Bisa dipakai". Vision dan Suara → Teks hanya dibuktikan dengan "model menjawab", bukan dinilai benar-salahnya. Model gambar dan suara memakai kuota nyata saat discan (1 gambar / 1 klip pendek), dan suara pada TTS memakai suara bawaan adaptor, yang bisa ditolak provider tertentu.
- Model gambar OpenRouter dibuat lewat chat (bukan endpoint `/images`), jadi hasilnya bergantung pada model yang mendukung keluaran gambar.
- Rumus LaTeX dan diagram Mermaid tidak dirender.
- Memory Auto bisa keliru menilai catatan usang (maksimal 3 dihapus per balasan); periksa daftarnya sesekali.
- Lampiran disimpan utuh di berkas chat (base64), jadi chat dengan banyak gambar besar akan membengkak.
- Tidak ada mode bandingkan beberapa model sekaligus. Untuk membandingkan, ganti model lalu tekan buat ulang.

## Tes

```sh
node --test
```

Menjalankan server dengan provider tiruan (`mock.js`) untuk ketiga adapter, streaming, Stop, gambar, suara, riwayat, dan keamanan. Tidak butuh API key atau internet.

- **Warna sintaks di editor Incode** mengikuti ekstensi berkas (JS/TS, Python, HTML/Vue/Svelte, CSS, JSON, YAML/TOML/INI, Markdown, Dockerfile, shell, SQL, C/C++, Java, Go, Rust, PHP, dan lainnya). Berkas di atas 200 KB tampil tanpa warna agar mengetik tetap ringan.
- **Lampiran di chat Incode.** Ikon klip (atau tempel/seret berkas): gambar, PDF, audio, dan berkas lain. Berkas teks disisipkan ke pesan, selebihnya dikirim biner dan hanya menyertai pesan terakhir. Bila model pertama belum terbukti (lewat Scan) bisa membaca jenis itu, muncul peringatan sebelum kirim.

## Incode: berpindah model otomatis

Model 1, 2, dan 3 dipakai berurutan. Model yang error, kehabisan token atau kuota, belum dibayar, ditolak API key-nya, atau tidak merespons digantikan model berikutnya. Model berikutnya menerima permintaan asli ditambah ringkasan serah-terima (langkah yang sudah OK atau gagal, berkas yang diubah, catatan terakhir), bukan seluruh riwayat. Bila provider melaporkan sisa token hampir habis, pekerjaan dihentikan lebih dulu dan diringkas oleh model itu sendiri. Model yang bermasalah dicoret untuk sisa tugas dan dilewati sementara di tugas berikutnya (3 menit untuk batas sementara, 10 menit untuk saldo, key, atau model rusak; mengganti API key langsung mencabutnya). Model yang tersisa yang diandalkan; hanya bila model terakhir kena batas sementara, Incode menunggu sebentar lalu mencoba lagi (maksimal 2 kali). Sebelum menyatakan selesai, AI diminta menguji perubahannya dan memperbaiki error yang ketemu (bisa dimatikan di Pengaturan > Incode).

Sebagian model (misalnya DeepSeek) menulis pemanggilan alat dengan format aslinya (DSML) alih-alih blok `<tool ...>`. Incode membaca format itu juga, mendorong model menulis ulang bila formatnya rusak, dan pindah ke model berikutnya bila tetap salah dua kali.

## Baru di V.0.0.7
- **Mode Rencana = tanya-jawab.** AI meneliti proyek, lalu bertanya dengan opsi A/B/C (termasuk pilihan warna, gaya, tata letak) dan "Lainnya, tulis sendiri". Tekan "Kirim jawaban" untuk lanjut bertanya; AI menutup dengan rencana + tanda siap, lalu "Setujui dan kerjakan". Mode tetap menyala selama tanya-jawab.
- **Jeda model bermasalah**: bawaan 5 menit, atur di Pengaturan > Incode (0 = tanpa jeda).
- **Tools Termux**: Pengaturan > Tools Termux. Daftar paket, klik untuk deskripsi, versi, perintah, cara pakai; tombol menjalankan `--version`/`--help`.
- **Pencarian web**: Pengaturan > Media > Pencarian web (DuckDuckGo tanpa key, Tavily, Brave, Serper, SearXNG; key hanya di server). Chat: tombol globe. Incode: alat `web_search` dan `web_fetch` (izin "Web" di pengaturan Incode).

## V.0.0.8
- Mode Rencana: bila AI menjawab tanpa pertanyaan berpilihan atau `<ready/>`, server otomatis memintanya mengulang (maks. 2 kali). Kartu tanpa pilihan menawarkan "Minta pilihan" dan "Langsung kerjakan", bukan persetujuan.
- Jawaban yang hanya berjanji ("baca dulu... lalu tulis ulang") didorong memanggil alat, juga setelah beberapa berkas dibaca.

## V.0.0.9
- `edit_file` menerima banyak gaya penulisan model: `<old>/<new>`, `<search>/<replace>`, blok SEARCH/REPLACE, dan atribut `old`/`new`.
- Bila edit gagal, hasil alat menyertakan isi berkas (bernomor baris). Setelah 2 kali gagal pada berkas yang sama, AI diarahkan menulis ulang seluruh berkas dengan `write_file` (tidak lagi mengulang edit atau memakai `sed`).

## V.0.0.10
- Mode Rencana: tombol hanya menyalakan mode (tidak lagi mengirim apa pun). Setelah perintah dikirim, AI menilai apakah perintah sudah jelas; bila ada yang harus ditebak (tampilan, fitur, tumpukan teknologi) ia bertanya dengan pilihan A/B/C plus "Lainnya"; bila jelas ia menulis "Saya mengerti kamu ingin: ..." + rencana + `<ready/>`.
- Berkas yang sama tidak dibaca ulang bila tidak berubah; perintah yang sama gagal 2 kali diberi petunjuk mengubah pendekatan; AI dilarang membuat berkas yang tidak diminta.
- Kartu alat: nama alat tampil, perintah, perubahan (lama/baru), dan galat terbuka otomatis.

## V.0.0.11
- Perintah `pkill -f` / `pgrep -f` otomatis diamankan (pola dikurungi) agar tidak mematikan shell-nya sendiri (penyebab "exit -"); proses yang mati karena sinyal kini dijelaskan.
- Berkas yang sudah dibaca utuh dan tidak berubah tidak dibaca ulang (rentang baris pun diarahkan memakai isi sebelumnya).
- Warna sintaks: perintah terminal, diff edit (lama/baru), hasil baca berkas, dan blok kode tanpa label bahasa (ditebak dari isinya).

## V.0.0.12
- Jawaban kosong dari model kini dianggap gagal (sebelumnya tugas "selesai" tanpa pesan): pindah ke model lain, atau bila tidak ada lagi, tampil pesan "Semua model Incode gagal" beserta alasannya.
- Label model pada pesan memakai model yang benar-benar dipakai. Kartu "Model diganti" menampilkan model yang gagal, alasannya, model pengganti, dan lama jeda; kartu "Model dilewati" menampilkan sisa menit jeda.
- Ringkasan akhir: setelah tugas selesai, langkah kerja dirapikan dalam satu kartu dan di bawah jawaban tampil "Ringkasan perubahan" (berkas yang diubah dengan potongan kode lama/baru berwarna, serta perintah yang dijalankan).

## V.0.0.13: tiga peran AI di Incode
Pengaturan > Incode kini punya tiga peran:
1. **Coding (Pekerja)**: 2 slot (utama + cadangan) yang mengerjakan tugas.
2. **Vision (Pembaca)**: 2 slot. Lampiran gambar/dokumen di Incode dibaca otomatis oleh Vision, lalu ringkasannya dikirim ke Pekerja. Vision juga menilai tangkapan layar halaman web (alat `view_page`).
3. **Pemformat**: 1 model populer dan andal yang merapikan jawaban akhir; perubahan berkas tampil di atas, jawaban asli Pekerja tetap bisa dibuka.

`view_page` memeriksa struktur halaman (judul, viewport, berkas rujukan, sintaks JS, id yang dicari JS, kurung CSS) dan, bila browser headless terpasang (`pkg install x11-repo; pkg install chromium`), mengambil tangkapan layar ponsel dan desktop yang dinilai Vision. Tanpa browser, AI hanya melaporkan pemeriksaan struktur dan mengakuinya. Setelah mengubah HTML/CSS, verifikasi mewajibkan AI melihat halamannya.
