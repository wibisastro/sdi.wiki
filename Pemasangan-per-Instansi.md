# Pemasangan per Instansi

Aplikasi adalah **app pada kerangka kerja phpVB v5.1.x**, bukan program berdiri sendiri.

## 1. Prasyarat

- PHP 8.4, MySQL 8, Apache/Nginx
- Kerangka kerja [phpVB v5.1.x](https://github.com/wibisastro/phpVB) dan komponen `gov2*` pendukung
- SSO **Beo** (`beo.gov3.id`) untuk login, atau mode lokal tanpa login saat pengembangan

## 2. Letakkan app

```bash
git clone https://github.com/wibisastro/sdi.git <folder-clone>
ln -sfn <folder-clone> <akar-framework>/apps/sdi
```

Nama folder wajib `sdi` — namespace aplikasi `App\sdi` dan awalan URI `/sdi`.

## 3. Basis data

Buat skema khusus untuk instansi (mis. `kab_<instansi>`), lalu jalankan berkas migrasi di `sql/`
sesuai kebutuhan: `table.sql`, `index.sql`, `view.sql`, `dcat_metadata.sql`, `history_metadata.sql`,
`penugasan.sql`, `telaah.sql`, `instansi_kecamatan.sql`, `statistik_akses.sql`, `statistik_portal.sql`,
`pelatihan.sql`, `copy.sql`.

## 4. Berkas yang sengaja tidak ada di repositori

Semuanya dibuat manual di server dan tidak di-commit:

| Berkas | Isi |
|---|---|
| `xml/dsnSource.dev.xml` / `.prod.xml` | koneksi basis data app (templat: `xml/_dsnSource.dev.xml`) |
| `xml/superuser.xml` | daftar akun webmaster instansi (templat: `xml/_superuser.xml`) |
| `js/sdi-kunci.js` | kunci pihak ketiga, mis. Google Maps (templat: `js/_sdi-kunci.dev.js`) |
| `xml/agen.secret` atau `SDI_AGEN_SECRET` | rahasia gerbang sesi agen MCP |
| `xml/dssd.secret` atau `SDI_DSSD_API_KEY` | kunci DSSD/e-Walidata |

## 5. Pemetaan domain ke app

Dilakukan pada **instance server** di `core/config/config.dev.xml` / `config.prod.xml`: domain instansi
→ app `sdi`, beserta registry wilayah dan instansi yang bersangkutan. Pemetaan ini tidak ada di
repositori kerangka kerja.

## 6. Uji pasang

- `GET /sdi/index` → halaman beranda tampil, menu terbaca dari `xml/menu.xml`
- `GET /sdi/<modul>/manifes` → manifest modul (bukti rute dan sesi berfungsi)
- Login lewat SSO Beo, lalu buka satu daftar data dan satu halaman metadata
- Uji tolak akses: akun tanpa penugasan tidak boleh melihat entri instansi lain

## 7. Keamanan

- Jangan pernah menyimpan kunci atau kredensial di repositori; gunakan berkas rahasia di server.
- Kunci yang pernah muncul pada riwayat lama sudah diganti — rotasi ulang bila menyalin riwayat lama.
- Batasi origin CORS bila portal dipakai oleh aplikasi sisi klien lain.
