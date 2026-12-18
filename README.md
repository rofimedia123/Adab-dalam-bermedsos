# Adab & Etika Bermedia Sosial — Versi Konten Kreator & Netizen

Website edukasi interaktif **satu halaman** (`index.html`) untuk belajar adab bermedia sosial lewat chat box, maskot kucing chibi **Tedi**, dan simulasi "Cek Sebelum Posting / Komentar". Semua HTML, CSS, JavaScript, dan ilustrasi SVG menyatu dalam satu file tanpa dependensi eksternal.

![Pratinjau tampilan desktop](docs/preview-desktop.png)

## Fitur

- **Pilih peran** — tombol **Konten Kreator** dan **Netizen / Penonton**; daftar poin adab menyesuaikan peran yang dipilih.
- **Chat box interaktif + maskot** — setiap poin adab diklik, Tedi menampilkan ekspresi baru (senang, bangga, mikir, khawatir, kaget, tenang), stiker emotikon, contoh komentar **kurang tepat** vs **bijak**, dan catatan singkat.
- **Simulasi "Cek Sebelum Posting / Komentar"** — 4 situasi yang bisa diklik: reaksi maskot, checklist pertimbangan, verdict, dan saran tindakan terbaik.
- **Responsif** — nyaman dibaca di laptop maupun HP.
- **Aksesibel** — tombol memakai `aria-pressed`, chat memakai `role="log"` + `aria-live`, fokus keyboard jelas, dan animasi dihormati lewat `prefers-reduced-motion`.
- **100% offline** — tidak ada CDN, font eksternal, gambar eksternal, atau pelacakan.

## Poin Adab

### Konten Kreator

| # | Poin | Inti |
|---|------|------|
| 1 | Unggah konten bermanfaat & mengedukasi | Beri ilmu atau hiburan sehat, bukan cuma kejar views. |
| 2 | Jaga tutur kata & kejujuran judul/caption | Bahasa sopan, caption jujur, tanpa clickbait lebay. |
| 3 | Hargai karya & privasi orang lain | Minta izin, cantumkan kreator asli, jangan sebar data pribadi. |
| 4 | Respons audiens secara sehat | Balas santun, terima kritik, laporkan yang toxic. |

### Netizen / Penonton

| # | Poin | Inti |
|---|------|------|
| 1 | Tidak menghujat atau berkata kasar | Kritik boleh tajam, jangan menyakiti. |
| 2 | Tidak saling menghina antarpengguna | Beda selera boleh, jangan nyerang orangnya. |
| 3 | Cek fakta sebelum share | Jangan mudah percaya & menyebar info viral tanpa sumber. |
| 4 | Menjaga etika berkomentar | Relevan, sopan, tidak spam atau membocorkan data. |

## Simulasi

| Situasi | Verdict | Saran tindakan |
|---------|---------|----------------|
| Info bencana tanpa sumber | Tahan dulu | Cek situs resmi/media kredibel; kalau tidak ada, jangan sebar. |
| Komentar penuh hujatan | Jangan dibalas hujatan | Tulis kritik spesifik, atau diam + laporkan/blokir. |
| Ide konten edukatif | Aman & bermanfaat | Produksi, tulis caption jujur, cantumkan sumber. |
| Caption clickbait kosong | Perbaiki caption dulu | Judul harus menggambarkan isi; menarik boleh, bohong jangan. |

## Menjalankan

Langsung buka `index.html` di browser (klik dua kali), atau jalankan server lokal:

```bash
# Python 3
python -m http.server 8000
# lalu buka http://localhost:8000
```

Tidak ada proses build maupun `npm install`.

### Publikasi lewat GitHub Pages (opsional)

Buka **Settings → Pages → Build and deployment → Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.

## Struktur Proyek

```text
adab-etika-bermedsos/
├── index.html              # seluruh aplikasi: HTML + CSS + JS + SVG maskot
├── README.md
└── docs/
    ├── preview-desktop.png
    └── preview-mobile.png
```

Di dalam `index.html`:

| Bagian | Isi |
|--------|-----|
| `<style>` | Variabel warna di `:root`, layout, animasi, aturan ekspresi maskot, media query |
| `<template id="mascotTpl">` | Ilustrasi SVG maskot kucing Tedi beserta 6 ekspresi (`f-happy`, `f-proud`, `f-think`, `f-worry`, `f-shock`, `f-calm`) |
| `ROLES` | Data peran, poin adab, contoh komentar kurang tepat/bijak, dan catatan |
| `SCENARIOS` | Data situasi simulasi, checklist, verdict, dan saran tindakan |

## Kustomisasi Cepat

- **Warna & aksen** — ubah variabel di `:root` pada bagian `<style>`.
- **Isi materi** — sunting objek `ROLES` dan array `SCENARIOS` di dalam `<script>`.
- **Ekspresi maskot** — SVG memakai atribut `data-mood` (`happy`, `proud`, `think`, `worry`, `shock`, `calm`); tambah grup `.m-face.f-<mood>` lalu daftarkan selektornya di CSS.
- **Skrip & gaya** — semuanya vanilla JavaScript dan CSS, tanpa framework.

## Teknologi

- HTML5, CSS3, JavaScript (vanilla)
- SVG inline untuk maskot dan dekorasi
- Emoji sistem untuk ikon dan stiker

## Catatan

- Maskot **Tedi** adalah karakter kucing chibi orisinal yang digambar langsung dengan SVG; tidak memakai aset pihak ketiga.
- Materi bersifat edukatif umum dan bukan nasihat hukum.
