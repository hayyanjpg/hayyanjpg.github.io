# hayyanjpg.github.io

Situs portofolio pribadi Hayyan Nashrulloh — AI Engineer & Full-Stack Developer.
Situs statis tanpa build step, di-deploy lewat GitHub Pages dari branch `main`.

## Halaman

- `index.html` — beranda: profil, skill, pengalaman, proyek, otomasi QA, sertifikat, kontak
- `case-studies/bogana.html` — studi kasus Bogana AI ERP System
- `case-studies/reconciliation.html` — studi kasus reconciliation pipeline
- `case-studies/sift-qa-automation.html` — studi kasus otomasi QA SIFT
- `case-studies/sql-sift.html` — studi kasus analisis SQL SIFT
- `notes/engineering.html` — catatan engineering

## Struktur

```
assets/css/         styles.css, theme.css
assets/js/          main.js, gsap-init.js
assets/image/       gambar proyek dan profil
assets/sertifikat/  sertifikat dan CV
```

## Menjalankan lokal

Karena semua halaman statis, cukup jalankan server statis dari root repo:

```bash
python -m http.server 8000
# buka http://localhost:8000
```

## Fitur

- Dwibahasa ID/EN lewat atribut `data-id` dan `data-en`
- Tema terang/gelap lewat tombol tema di header
- Animasi GSAP + ScrollTrigger yang menghormati `prefers-reduced-motion`
- Tanpa framework dan tanpa proses build

## Deploy

Push ke branch `main`. GitHub Pages menyajikan isi repo apa adanya di
https://hayyanjpg.github.io.
