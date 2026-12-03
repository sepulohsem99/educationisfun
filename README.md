# Ilmu Tanpa Henti — Hari Akhirat

Kuiz interaktif PWA untuk topik **Beriman Kepada Hari Akhirat**.
Setiap jawapan betul menambah pahala; setiap jawapan salah menambah dosa dan
menggerakkan penunjuk ke arah neraka.

**Live:** https://educationisfun.pages.dev

## Ciri

- 14 soalan objektif (4 pilihan jawapan), Bahasa Melayu
- Skrin mula: nama/nama kumpulan + 10 pilihan avatar (5 perempuan, 5 lelaki)
- Meter NERAKA ⇄ SYURGA bergerak ikut nisbah pahala/dosa
- Umpan balik serta-merta dengan dalil (surah & ayat) bagi setiap soalan
- Keputusan: skor %, gred, pecahan 4 tema, ulasan soalan yang tersasar
- PWA: boleh install ke home screen, berfungsi offline (service worker)
- Mobile-first, tema navy + gold

## Fail

| Fail | Keterangan |
|---|---|
| `index.html` | Keseluruhan app (HTML + CSS + JS, satu fail) |
| `manifest.json` | Metadata PWA |
| `sw.js` | Service worker — cache offline |
| `icon-192.png` / `icon-512.png` | Ikon app |

## Deploy

Cloudflare Pages, dihubungkan ke repo ini.

- Framework preset: **None**
- Build command: *(kosong)*
- Output directory: `/` (root)

## Topik

- Maksud Hari Akhirat & alam barzakh
- Nama-nama Hari Akhirat (Yaum al-Qiyamah, al-Din, al-Hisab, dll.)
- Tanda kecil & tanda besar Kiamat
- Hikmah beriman kepada Hari Akhirat

Dibina oleh **Ustaz Afiq**.
