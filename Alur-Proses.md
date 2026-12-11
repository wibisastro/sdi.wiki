# Alur Proses

Satu siklus data pada portal SDI:

```
Sekretariat → Perencanaan → Pengumpulan → Pemeriksaan → Penyebarluasan → Pemanfaatan
```

| Tahap | Keluaran | Modul |
|---|---|---|
| **Sekretariat** | pemantauan jalannya proses, rekap status | `pantau` |
| **Perencanaan** | daftar data yang akan diproduksi, metadata awal, standar & klasifikasi, data dasar | `daftardata`, `metadata`, `klasifikasidata`, `koderef` |
| **Pengumpulan** | isi data per dataset (webgrid), impor dari berkas, rekap & snapshot | `perdataset`, `importxls` |
| **Pemeriksaan** | telaah metadata (Pembina Data) dan telaah sektoral (Walidata) — berjenjang | `metadata`, `pantau` |
| **Penyebarluasan** | katalog Terbuka, berkas DCAT-US 1.1 (`data.json`), endpoint publik, e-Walidata/DSSD | `dcat`, `terbuka`, `ewalidata` |
| **Pemanfaatan** | analisis, kueri kustom, peta/tematik, unduh hasil | `kueri`, `opd`/spasial, `publik/` |

## Lapisan mutu

Penilaian kematangan tata kelola (SKM dan kendali mutu atas pekerjaan berbasis AI) dipakai sebagai
lapisan pemeriksaan, bukan sebagai modul terpisah pada aplikasi: hasilnya menjadi catatan pada
telah dan status data.

## Status data

Setiap dataset bergerak melalui status pengajuan → pemeriksaan → persetujuan → penyebarluasan.
Status inilah yang dilihat pada `pantau` dan pada daftar data publik.
