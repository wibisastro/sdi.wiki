# SDI — dokumentasi aplikasi

Wiki aplikasi **SDI** (Satu Data Indonesia) untuk instansi pemerintah — portal katalog, metadata,
dan pemanfaatan data, dibangun di atas kerangka kerja [phpVB v5.1.x](https://github.com/wibisastro/phpVB).

Implementasi yang berjalan: Kabupaten Sumenep (`sumenepkab.gov3.id`) dan Kabupaten Kutai Kartanegara
(`becik.kukarkab.go.id`). Aplikasi dibuat agar instansi lain dapat memakainya: identitas instansi
(wilayah, instansi, koneksi basis data, menu) datang dari konfigurasi server, bukan dari kode.

## Isi wiki

| Bagian | Untuk siapa |
|---|---|
| [Mulai dan Akun](Mulai-dan-Akun) | pengguna baru: login, peran yang melekat pada akun |
| [Peran dan Hak Akses](Peran-dan-Hak-Akses) | pengelola: siapa boleh apa |
| [Alur Proses](Alur-Proses) | tahapan satu data dari perencanaan sampai pemanfaatan |
| [Panduan per Modul](Panduan-per-Modul) | manual per modul (MVC) aplikasi |
| [Pemasangan per Instansi](Pemasangan-per-Instansi) | admin: pasang aplikasi di server instansi lain |
| [Gerbang Agen MCP](Gerbang-Agen-MCP) | memakai aplikasi lewat agen AI |
| [Bantuan dan Galat](Bantuan-dan-Galat) | masalah yang sering muncul |
| [Rilis](Rilis) | versi aplikasi dan versi kerangka acuan |

## Sumber yang lebih rinci

- `README.md` dan `LICENSE` (GNU AGPL-3.0) di repositori ini
- `view/<modul>/readme.md` — catatan teknis tiap modul; juga tersedia sebagai endpoint
  `GET /sdi/<modul>/manifes` pada aplikasi yang berjalan
- [phpVB v5.1.x](https://github.com/wibisastro/phpVB) — kerangka kerja, komponen `gov2*`, sesi SSO

Wiki ini merangkum dan menautkan. Bila ada perbedaan antara wiki dan kode, **kode yang benar** —
halaman wiki menandai tanggal verifikasi terakhirnya.

## Kontribusi

Koreksi dokumentasi silakan kirim sebagai suntingan langsung di wiki ini, atau sebagai issue pada
repositori. Sebutkan modul dan versi aplikasi yang Anda pakai agar mudah ditelusuri.
