# BIN-CAT HTML Simulator (`simulasi-skd-skb`)

Aplikasi web simulasi ujian **SKD CPNS berbasis CAT BKN** (**100% Frontend / HTML-Only, Zero Backend**) yang dapat dibuka langsung di browser tanpa server Python, Node.js, maupun database eksternal, serta siap dijalankan melalui GitHub Pages.

## Fitur Utama
- **Kisi-Kisi & Passing Grade Resmi (KepmenPANRB No. 321/2024 & Pola FR SKD BIN):**
  - **TWK** (Nasionalisme, Integritas, Bela Negara/ATHG, Pilar Negara, Bahasa Indonesia/Inti Kalimat) — Benar `+5`, Salah `0` (PG: `65`).
  - **TIU** (Verbal Analogi Kata & Analogi Kalimat, Silogisme, Analitis; Numerik Berhitung Cepat, Deret, Perbandingan Kuantitatif, Soal Cerita Anggaran & Perbandingan Berbalik Nilai; Figural `<svg>` Dinamis) — Benar `+5`, Salah `0` (PG: `80`).
  - **TKP** (Pelayanan Publik, Jejaring Kerja, Sosial Budaya, TIK, Profesionalisme, Anti-Radikalisme) — Skala poin `1–5` pada tiap opsi A–E (PG: `166`).
- **51 Soal Bawaan Kontekstual** (17 TWK, 17 TIU termasuk 4 soal Figural `<svg>`, 17 TKP) + **Import Bank Soal JSON** (`template-soal.json`).
- **Mode Ujian Lengkap & Drill Subtes:** Pilihan Timer Proporsional, Timer Penuh 100 Menit, atau Tanpa Timer, dengan *auto-save* progres ke `localStorage`.
- **Tema Otomatis Sistem (Gelap / Terang):** Mengikuti `prefers-color-scheme` perangkat secara otomatis maupun manual (`Sistem / Terang / Gelap`).
- **Responsif Mobile & Desktop + UI 3D:** Navigasi tombol mengambang + drawer grid soal di mobile, *split-view* CAT BKN di desktop, dan tombol 3D taktil.
- **Analitik Chart.js & Optional AI Study Coach:** Grafik Radar/Batang penguasaan kisi-kisi + dukungan optional Gemini / Groq API Key langsung dari browser via `fetch()`.

## Cara Menjalankan
1. Buka langsung file [`index.html`](./index.html) di browser desktop atau mobile, atau aktifkan **GitHub Pages** pada branch `main`.
2. Untuk menambah soal secara lokal, gunakan format pada [`template-soal.json`](./template-soal.json) lalu unggah melalui menu **Import Bank Soal (JSON)** di halaman Beranda.
