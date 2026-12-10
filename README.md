# AI Lab

Lab AI lokal untuk **Termux (Android)**: chat dengan banyak penyedia model, scan kemampuan model, dan **Incode**, agen coding yang bisa membaca, menulis, dan menjalankan perintah di proyekmu lewat antarmuka web.

> **Lisensi:** bukan open source. Boleh dipakai (dijalankan apa adanya), **tidak boleh** diubah, disalin ulang, atau ditiru. Lihat [LICENSE](LICENSE).

## Fitur

- **Chat multi-provider**: OpenAI-compatible (Groq, OpenRouter, NVIDIA NIM, LLM7, dll.), Anthropic, dan Gemini. API key disimpan lokal.
- **Persona, memory, riwayat chat** tersimpan sebagai file JSON di perangkatmu.
- **Scan model**: uji kemampuan model (teks, gambar, suara, dokumen) memakai berkas contoh di `scan/`.
- **Pencarian web** (opsional): DuckDuckGo, Tavily, Brave, Serper, atau SearXNG.
- **Incode (agen coding)**:
  - Mode **Plan** (tanya-jawab sebelum bekerja) dan mode kerja.
  - Tool: baca/tulis/edit file, jalankan perintah, `web_search`, `web_fetch`, `view_page`.
  - Izin per kategori (baca, tulis, jalankan, web): Izinkan / Tanya / Tolak.
  - Tiga peran model: **Pekerja** (coding, 2 slot cadangan), **Pembaca** (vision, 2 slot), **Pemformat** (merapikan jawaban akhir).
  - Otomatis pindah model bila gagal, dengan jeda (cooldown) yang bisa diatur.
  - `view_page`: membuka halaman hasil buatannya dan memeriksa tampilannya (screenshot).
  - Ringkasan perubahan di akhir tugas (file yang berubah + potongan kode).
- Tugas tetap berjalan di server walau browser ditutup.
- **Tanpa dependensi npm.** Hanya Node.js.

## Kebutuhan

| Kebutuhan | Keterangan |
|---|---|
| Termux | Dari F-Droid atau GitHub (bukan Play Store versi lama) |
| Node.js >= 18 | `pkg install nodejs` |
| unzip | `pkg install unzip` (untuk membuka zip) |
| API key | Minimal satu provider (banyak yang punya paket gratis) |
| Chromium (opsional) | Hanya untuk `view_page` / screenshot: `pkg install x11-repo` lalu `pkg install chromium` |

Bisa juga dijalankan di Linux/macOS/Windows selama ada Node.js >= 18.

## Pemasangan

```sh
pkg update && pkg upgrade
pkg install nodejs unzip git
git clone https://github.com/FI-Official/AI-Lab.git
cd ai-lab
sh start.sh          # atau: node server.js
```

Buka **http://localhost:8787** di browser HP.

Folder `data/` dibuat otomatis saat pertama jalan.

## Pemakaian pertama

1. Buka **Settings > Provider**, tambahkan provider dan tempel API key.
2. Ambil daftar model, pilih satu, lalu mulai **Chat**.
3. Untuk Incode: buka tab **Incode**, pilih proyek (folder kerja), atur izin, dan isi model Pekerja di **Settings > Incode**.
4. Untuk pencarian web: **Settings > Pencarian**, pilih mesin (DuckDuckGo tanpa key; lainnya butuh key).
5. Cek alat Termux yang terpasang di **Settings > Tools Termux**.

## Pengaturan (environment variable)

| Variabel | Bawaan | Fungsi |
|---|---|---|
| `PORT` | `8787` | Port server |
| `HOST` | `127.0.0.1` | Alamat dengar. Jangan ubah ke `0.0.0.0` kecuali paham risikonya |
| `DATA_DIR` | `./data` | Lokasi data (config, chat, proyek) |

Contoh: `PORT=9000 node server.js`

## Struktur

```
server.js      server HTTP, API, SSE
agent.js       agen Incode dan protokol tool
projects.js    manajemen proyek Incode
scan.js        pemindai kemampuan model
search.js      pencarian web
shot.js        screenshot halaman (view_page)
tools.js       detektor alat Termux
public/        antarmuka web (HTML/CSS/JS)
logo/          (opsional) logo penyedia, taruh sendiri
scan/          (opsional) berkas contoh untuk scan model
data/          data pribadi, dibuat otomatis, TIDAK ikut repo
```

## Keamanan (baca ini)

- API key disimpan **polos** di `data/config.json`. Jangan bagikan folder `data/`.
- Incode dapat **menjalankan perintah dan mengubah file** di perangkatmu bila izin disetel "Izinkan". Pakai "Tanya" untuk proyek penting.
- Tanpa login. Biarkan `HOST=127.0.0.1`; membuka ke jaringan berarti siapa pun di jaringan itu bisa memakai API key-mu.
- `web_fetch` hanya memeriksa nama host, belum melindungi dari DNS rebinding.

## Batasan yang diketahui

- `view_page` bergantung pada Chromium headless; belum diuji luas di berbagai perangkat Termux.
- Berkas yang memuat teks literal `</tool>` tidak bisa ditulis lewat `write_file`.
- Pencarian DuckDuckGo lewat scraping bisa diblokir sewaktu-waktu.
- Hasil sangat bergantung pada kualitas model yang dipakai.

## Tes

```sh
node --test
```

## Lisensi

Hak cipta (c) 2026 [NAMA ANDA]. Seluruh hak dilindungi. Lihat [LICENSE](LICENSE).
Komponen pihak ketiga (`marked`, MIT) tetap memakai lisensinya sendiri: `public/vendor/marked.LICENSE`.
Logo/merek penyedia AI milik pemiliknya masing-masing.

Riwayat versi lama: [CHANGELOG.md](CHANGELOG.md).
