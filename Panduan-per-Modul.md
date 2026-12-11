# Panduan per Modul

Setiap pengendali (MVC) pada aplikasi dapat dipakai sebagai halaman maupun sebagai antarmuka JSON
dengan sesi yang sama. Catatan teknis tiap modul ada di `view/<modul>/readme.md`, dan dapat dibaca
dari aplikasi yang berjalan lewat `GET /sdi/<modul>/manifes`.

## Katalog & metadata

| Modul | Kegunaan |
|---|---|
| `daftardata` | daftar data, status, dan pengajuan |
| `metadata` | atribusi, cakupan, terminologi, hak cipta, klasifikasi per dataset |
| `klasifikasidata`, `sifatdata` | Terbuka / Terbatas / Tertutup dan sifat data |
| `koderef`, `standardata` | kode referensi dan standar data |
| `dcat`, `terbuka` | katalog publik dan berkas DCAT-US 1.1 (`data.json`) |
| `history` (via `metadata`) | riwayat perubahan metadata dan pemulihan versi |

## Entri & pengolahan data

| Modul | Kegunaan |
|---|---|
| `perdataset` | webgrid entri per dataset (rumus, rekap, validasi) |
| `webgrid_statistik` | rekap dan statistik turunan |
| `importxls` | impor berkas xlsx/csv/json/xml secara idempoten |
| `dataset`, `datadelete`, `copy` | pengelolaan isi dataset dan penyalinan |
| `pantau` | dashboard pemantauan per grup proses |
| `kueri` | kueri kustom hanya-baca atas data, agregat maupun detail |

## Tata kelola & peran

| Modul | Kegunaan |
|---|---|
| `member`, `datamember` | pencatatan anggota dan atributnya |
| `penugasan` | penugasan OPD dan wilayah ke akun |
| `produsendata`, `walidata`, `pembinadata`, `pembinaspasial` | peran Produsen Data, Walidata, Pembina Data, Pembina Spasial |
| `sekretariat` | monitoring jalannya proses |
| `akses`, `memberadmin` (via `member`/`penugasan`) | hak akses per akun |

## Wilayah, instansi, dan spasial

| Modul | Kegunaan |
|---|---|
| `wilayah`, `ref_wilayah` | referensi wilayah (kabupaten, kecamatan, desa/kelurahan) |
| `opd`, `opdmember`, `ref_satuan`, `ref_referensi`, `ref_urusan` | referensi instansi dan referensi umum |
| `apispatial`, `interopdata` | endpoint spasial dan interoperabilitas |
| unggah KML, `pembinaspasial` | berkas spasial dan telaahnya untuk Satu Peta |

## Integrasi & layanan tambahan

| Modul | Kegunaan |
|---|---|
| `apidata` | endpoint data berbatas untuk sistem lain |
| `ewalidata`, `ewalidata_ref_dssd` | sinkronisasi e-Walidata / rujuk DSSD |
| `agen` | gerbang sesi untuk agen AI (lihat [Gerbang Agen MCP](Gerbang-Agen-MCP)) |
| `pelatihan`, `forumdata` | pelatihan dan diskusi pengguna |
| `p3kebnba`, `p3kekeluarga`, `stunting`, `ref_puskesmas` | contoh dataset tematik pada implementasi Sumenep |

> Modul tematik (`stunting`, `p3ke*`, `ref_puskesmas`) adalah contoh penerapan — instansi lain boleh
> menghapus atau menggantinya dengan dataset sendiri.
