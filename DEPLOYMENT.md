# Publikasi fardan.id

Repository: https://github.com/b4ss3k/fardan.id

Pengaturan Pages: https://github.com/b4ss3k/fardan.id/settings/pages

GitHub Pages menggunakan branch `main`, folder `/`, dengan custom domain `fardan.id`.

## DNS yang perlu dipasang

Daftarkan custom domain pada GitHub Pages terlebih dahulu (sudah dilakukan), lalu atur DNS di penyedia domain:

| Type | Host / Name | Value | TTL |
| --- | --- | --- | --- |
| A | @ | 185.199.108.153 | 300 atau Auto |
| A | @ | 185.199.109.153 | 300 atau Auto |
| A | @ | 185.199.110.153 | 300 atau Auto |
| A | @ | 185.199.111.153 | 300 atau Auto |
| CNAME | www | b4ss3k.github.io | 300 atau Auto |

Saat diperiksa pada 25 Desember 2026, `fardan.id` masih memiliki A record `103.214.112.181`. Ganti record web lama ini dengan empat A record di atas. Jika ada record AAAA, ALIAS, atau CNAME yang bertentangan pada host yang sama, sesuaikan untuk GitHub Pages. Jangan menghapus record email (MX, SPF, DKIM, DMARC) atau TXT lain yang tidak terkait website. Nameserver tidak perlu diganti jika panel DNS yang sekarang tetap digunakan.

Untuk panel yang meminta nama domain lengkap, gunakan `fardan.id` untuk `@` dan `www.fardan.id` untuk `www`. Target CNAME tidak memakai `https://` atau nama repository.

## Setelah DNS tersimpan

1. Buka pengaturan Pages dan tunggu DNS check berhasil.
2. Tunggu sertifikat HTTPS tersedia, lalu aktifkan Enforce HTTPS.
3. Uji https://fardan.id dan https://www.fardan.id, termasuk halaman About dan gambar profil.
4. Propagasi DNS dan kesiapan HTTPS dapat membutuhkan hingga 24 jam.

GitHub menyarankan verifikasi kepemilikan domain melalui Settings akun > Pages. Jika dilakukan, salin TXT verifikasi yang dibuat GitHub ke panel DNS; nilainya spesifik akun dan tidak boleh dikarang.

Dokumentasi resmi:
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Update berikutnya

Edit situs, cek preview, lalu jalankan dari folder proyek ini:

```powershell
git add .
git commit -m "Update website content"
git push
```

GitHub Pages akan menerbitkan pembaruan secara otomatis.
