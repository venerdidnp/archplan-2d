# archplan-2d

Software rasterizer 2D *from scratch* (JavaScript murni) dan penampil denah arsitektur (floor plan) interaktif memakai Three.js.

---

## 🚀 Cara Menjalankan (Ikuti Urutan Ini)

### 0. Syarat

- **Node.js** terpasang (dites dengan v24.13.0). Cek: `node --version`
- **Browser** Chrome / Edge
- Terminal: PowerShell atau Git Bash

### 1. Buka terminal di folder proyek

```powershell
cd C:\Users\venerdi\Documents\archplan-2d
```

> Cara cepat: buka folder `archplan-2d` di File Explorer → klik bar alamat → ketik `powershell` → Enter.

### 2. Pasang dependency (cukup sekali)

```bash
npm install
```

> Kalau folder `node_modules` sudah ada, langkah ini boleh dilewati.

### 3. Jalankan tes (bukti semua benar)

```bash
npm test
```

Hasil yang diharapkan di baris paling akhir:

```
ALL CHECKS PASSED (16 ok)
```

### 4. Jalankan penampil denah di browser

```bash
npm run serve
```

Lalu buka **<http://localhost:3000>** di browser.
(Kalau port 3000 terpakai, lihat angka port yang ditampilkan di terminal.)

Berhenti: tekan **Ctrl + C** di terminal.

Yang bisa didemokan di halaman web:

| Elemen | Fungsi |
| --- | --- |
| Canvas denah | Denah Pusaka dirender dengan Three.js (garis = `THREE.Line`, siluet tertutup = `THREE.Mesh`) |
| Legenda (kanan) | 5 kategori: dinding, cella, tangga, shrine, sumbu — warna Viridis + bentuk marker unik |
| Toggle **Simulate deuteranopia** | Simulasi buta warna merah-hijau secara realtime |
| Tombol **Export PNG** | Mengunduh `plan_three.png` |

---

## 🖥️ Demo Rasterizer (Terminal)

**Semua perintah di bagian ini dijalankan dari folder `code/Module2`:**

```bash
cd code/Module2
```

Hasil gambar ditulis ke folder `out/` dalam format `.ppm`.

| Perintah | Apa yang didemokan | Output kunci di terminal |
| --- | --- | --- |
| `node draw_square.mjs --mode outline` | Kotak dari 4 garis Bresenham | `pixels lit: 24` |
| `node draw_square.mjs --mode fill` | Kotak diisi 2 segitiga + aturan top-left | `once = 36, twice = 0, gaps = 0` |
| `node triangle_gap_bug.mjs` | Bug celah/pixel ganda vs. diperbaiki top-left | `naive twice=12` → `fixed twice=0 gaps=0` |
| `node sample_centre_demo.mjs` | Sampel pusat pixel (4 px) vs sudut (9 px) | `centre rule: 4 pixels`, `corner rule: 9 pixels` |
| `node asterisk.mjs` | 24 garis radial Bresenham | `per-spoke length == max(\|dx\|,\|dy\|)+1: true` |
| `node wu_demo.mjs` | Anti-aliasing Wu: sRGB naif vs linear-light | `naive [128…]` vs `linear [188…]` |
| `node draw_plan.mjs --fill` | Render denah Pusaka dengan rasterizer sendiri | `8 polylines, 28 segments` |
| `node bench.mjs` | Forward vs backward rasterization (kecepatan) | rasio ±40–100× |
| `node contrast.mjs` | Kontras WCAG warna kategori (normal vs deuteranopia) | tabel + `min contrast` |
| `node compare.mjs out/wu_naive.ppm out/wu_linear.ppm` | Bandingkan 2 gambar (PSNR, SSIM) | `PSNR: 31.88 dB`, menulis `out/diff.ppm` |

> ⚠️ File `.ppm` tidak bisa dibuka di browser. Pakai **GIMP**, **IrfanView**, atau **VS Code** dengan ekstensi "PBM/PPM/PGM Viewer". Untuk demo ke dosen, cukup tunjukkan output terminal + penampil web.

> 💡 Tip: `compare.mjs` dan `draw_plan.mjs` menimpa file di `out/`. Kalau berubah di `git status`, kembalikan dengan `git checkout -- code/Module2/out`.

---

## 🎤 Alur Demo yang Disarankan (±5 menit)

1. `npm test` → tunjukkan **ALL CHECKS PASSED (16 ok)**.
2. `npm run serve` → buka <http://localhost:3000> → tunjukkan denah, legenda, toggle deuteranopia, tombol Export PNG.
3. `cd code/Module2` lalu:
   - `node draw_square.mjs --mode fill` → "tidak ada pixel ganda / celah".
   - `node triangle_gap_bug.mjs` → "tanpa aturan top-left: 12 pixel digambar dobel".
   - `node wu_demo.mjs` → "50% coverage: sRGB naif 128, linear-light 188".
   - `node bench.mjs` → "forward jauh lebih cepat dari backward".
4. Siap-siap pertanyaan dosen → baca `docs/viva.md` (15 pertanyaan + jawaban) dan `docs/laporan_modul2.md`.

---

## 🧯 Troubleshooting

| Masalah | Solusi |
| --- | --- |
| `node` / `npm` tidak dikenali | Pasang Node.js dari <https://nodejs.org>, lalu **tutup & buka ulang** terminal |
| `Cannot find module 'three'` / `serve` | Jalankan `npm install` di folder utama `archplan-2d` |
| Port 3000 sudah dipakai | Pakai port lain: `npx serve web -l 3001`, lalu buka `http://localhost:3001` |
| Halaman web kosong / "Memuat denah…" terus | Jangan buka `index.html` dengan klik dua kali — harus lewat `npm run serve` (modul ES butuh server) |
| Perintah `node draw_*.mjs` error file tidak ditemukan | Pastikan sedang di folder `code/Module2` (`cd code/Module2`) |
| Script PowerShell diblokir | Pakai Git Bash, atau jalankan `Set-ExecutionPolicy -Scope Process Bypass` |
| Tidak ada internet saat demo | Aman — Three.js sudah ada lokal di `web/vendor/`, `npm install` hanya perlu sekali sebelumnya |

---

## 📁 Struktur Folder

```
archplan-2d/
├── README.md            ← file ini
├── package.json         ← script: npm test, npm run serve
├── tests.mjs            ← menjalankan tes di code/Module2
├── web/                 ← penampil denah (Three.js): index.html, viewer.mjs, plan-core.mjs
│   └── vendor/          ← Three.js lokal (tanpa CDN)
├── code/Module2/        ← rasterizer from scratch + semua demo
│   ├── raster.mjs       ← Framebuffer, lineDDA, lineBresenham, triangle, barycentric, PPM
│   ├── wu.mjs           ← anti-aliasing Xiaolin Wu (linear-light vs sRGB)
│   ├── plan.mjs         ← muat denah JSON + worldToScreen (flip sumbu y)
│   ├── tests.mjs        ← 16 tes
│   └── out/             ← hasil gambar .ppm
└── docs/
    ├── laporan_modul2.md
    └── viva.md          ← persiapan tanya-jawab dosen
```

---

## 📖 Gambaran Proyek

1. **Software Rasterizer From-Scratch (`code/Module2/`):**
   - Garis manual: DDA dan Bresenham (`lineDDA`, `lineBresenham`).
   - Segitiga: edge function di pusat pixel `(x+0.5, y+0.5)` + aturan top-left (watertight) (`triangle`).
   - Interpolasi bobot barisentrik (`barycentric`).
   - Anti-aliasing garis Xiaolin Wu: linear-light vs naive sRGB (`wu.mjs`).
   - Ekspor citra PPM (`raster.mjs`).

2. **Web Plan Viewer 2D (`web/`):**
   - Penampil denah interaktif dengan Three.js (`viewer.mjs`, `index.html`).
   - Outline polyline → `THREE.Line`, siluet tertutup → `THREE.ShapeGeometry` (`THREE.Mesh`).
   - Legenda aksesibel 5 kategori: palet Viridis monotonik + marker SVG unik.
   - Simulasi deuteranopia realtime via filter SVG `feColorMatrix`.
   - Ekspor PNG (`plan_three.png`).

## ✅ Status & Verifikasi

Verified: Windows 11, Node v24.13.0 — `npm install` → `npm test` (16/16 ok) → `npm run serve` (HTTP 200 di `localhost:3000`); seluruh perintah demo di atas dijalankan ulang 2026-12-17 dan berhasil.
