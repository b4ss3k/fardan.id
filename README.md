# fardan.id

Website profil pribadi Fardan. HTML + CSS, tanpa build step atau instalasi package.

## Preview lokal

Dari folder ini, jalankan:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Buka http://localhost:8080. Atau buka `index.html` langsung di browser.

## Edit konten

- `index.html`: beranda, profil peneliti, serta ringkasan karya.
- `about.html`: biografi, detail pengalaman profesional, dan komunitas.
- `research.html`: minat riset dan konteks doctoral research.
- `work.html`: detail kontribusi pada proyek pilihan.
- `contact.html`: kontak umum tentang riset dan profil.
- `consulting.html`: pengalihan untuk URL lama ke Selected Projects.
- `styles.css`: tampilan dan pengaturan mobile.
- `favicon.svg`: ikon situs.
- `CNAME`: custom domain GitHub Pages.

Konten awal bersumber dari profil LinkedIn yang diberikan pengguna dan penjelasan pengguna tentang applied cryptography, PQC, serta defence. Research interests dibedakan dari pengalaman proyek. Belum ada klaim publikasi, proyek defence tertentu, atau capaian yang tidak diberikan.

## Periksa sebelum publikasi

- URL LinkedIn `https://www.linkedin.com/in/fardanfardan/` diambil dari tautan di dalam PDF sumber.
- Review bio, tanggal pengalaman, dan deskripsi kontribusi.
- Tambahkan topik PhD yang spesifik jika sudah siap ditampilkan.
- Tambahkan email, foto, CV versi publik, dan publikasi jika tersedia. Materi ini sengaja belum ditampilkan agar tidak ada kontak atau publikasi rekaan.
- Jangan upload PDF sumber LinkedIn, dokumen internal, token, atau file pribadi.

## Publikasi ke GitHub Pages

1. Buat repository publik khusus website di GitHub, misalnya `fardan.id`.
2. Kirim isi folder ini ke branch `main`. Bisa melalui GitHub Desktop (Add local repository, lalu Publish repository), Git CLI, atau upload files di GitHub. Pastikan berkas tersembunyi `.nojekyll` ikut.
3. Di repository, buka Settings > Pages.
4. Pilih Deploy from a branch, branch `main`, folder `/(root)`, lalu Save.
5. Untuk custom domain, isi `fardan.id` pada pengaturan Pages dan ikuti konfigurasi DNS di dokumentasi resmi. Jangan mengubah record email yang sudah ada.
6. Tunggu verifikasi domain dan sertifikat, lalu aktifkan Enforce HTTPS.
7. Atur `www.fardan.id` sesuai dokumentasi jika ingin memakai alamat tambahan.

Dokumentasi: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

Untuk Git CLI, buat repository Git terpisah di dalam folder ini sebelum mengirim apa pun. Folder induk `D:\GITHUB` sudah mempunyai `.git`; jangan mengirim repository induk beserta proyek lain.

## Catatan

Font menggunakan Google Fonts dengan fallback sistem. Situs tetap terbaca jika layanan font tidak tersedia. Tidak ada analytics, cookie, form, JavaScript, atau backend. Repository ini belum dipublikasikan otomatis.

## Pembaruan dari CV 2025

Tambahan: pendidikan, pengalaman industri sejak 2014, proyek konsultasi, publikasi, pengajaran, dan speaking. `publications.html` dan `teaching.html` merupakan halaman baru. Data bibliografi mengikuti CV; DOI dan URL penerbit belum diberikan. Status sertifikasi aktif tidak diasumsikan dari pelatihan lama. Nominal proyek, daftar nama mahasiswa, dan PDF CV asli tidak dimasukkan. Informasi terkini 2026 tetap mengikuti profil LinkedIn dan keterangan pengguna.

## Foto profil

Foto pada Home dan About memakai `assets/fardan-original.jpg`, salinan sumber pengguna. Crop 4:5 diatur secara non-destruktif melalui CSS `.portrait`; wajah dan piksel foto tidak diubah. File asli di Downloads tetap utuh.
