# Peran dan Hak Akses

Hak akses ditentukan oleh peran akun dan penugasan (instansi/wilayah) — bukan oleh menu yang
disembunyikan saja; permintaan ke rute yang tidak diizinkan ditolak.

| Peran | Lingkup kerja | Modul utama |
|---|---|---|
| **Produsen Data** | mengusulkan daftar data, mengisi entri, memperbaiki data miliknya | `daftardata`, `metadata`, `perdataset`, `importxls` |
| **Walidata Daerah** | pemeriksaan sektoral tingkat kabupaten: sah/tidak atas data yang diajukan | `pantau`, telaah sektoral |
| **Walidata Pendukung** | pemeriksaan tingkat kecamatan/kelurahan atas data wilayahnya | `pantau`, telaah sektoral |
| **Pembina Data** | telaah dan persetujuan **metadata** (klasifikasi, atribusi, hak cipta, terminologi) | `metadata`, `klasifikasidata` |
| **Pembina Spasial** | telaah berkas spasial (KML) dan kelayakannya untuk Satu Peta | unggah KML, `pembinaspasial` |
| **Admin Kecamatan** | penugasan dan monitoring data di wilayahnya | `penugasan`, `pantau` |
| **Webmaster** | konfigurasi aplikasi: peran akun, penugasan OPD/wilayah, referensi dasar | `member`, `penugasan`, `opd`, `wilayah`, `koderef` |

## Approval berjenjang

Pemeriksaan data berjalan **Kabupaten → Kecamatan → Kelurahan**:

- penolakan pada satu tingkat naik ke induk sebagai catatan;
- status *disetujui* pada induk tercapai setelah seluruh anak selesai diperiksa;
- status dapat dipantau pada `pantau` (per grup proses) dan pada halaman rincian data.

## Batas yang perlu diketahui

- Entri massal punya batas ukuran berkas dan jumlah sel; hasil besar dapat dialihkan ke berkas.
- Kueri kustom bersifat **hanya-baca** dengan batas baris dan batas waktu jalan.
- Data berklasifikasi Tertutup tidak muncul pada katalog publik.
