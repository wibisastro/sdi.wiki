# Rilis

## Status

| | |
|---|---|
| Status aplikasi | *staging* — dipakai aktif pada implementasi pertama |
| Kerangka acuan | phpVB **v5.1.25** |
| Lisensi | GNU **AGPL-3.0** (lihat `LICENSE`) |
| Riwayat | repositori ini memuat riwayat commit lengkap sebagai kronologi pengerjaan |

## Cara memeriksa versi yang berjalan

```bash
git -C <folder-app> log -1 --format='%h %ad %s' --date=short
git -C <akar-framework> log -1 --format='%h %ad %s' --date=short
```

Versi kerangka yang dipakai sebuah app sebaiknya dicatat bersama tanggal deploy instansi, karena
perilaku beberapa modul bergantung padanya.

## Catatan rilis

- Tag pembeku versi pada repositori publik belum dibuat. Sebelum tag dibuat, jangan memakai nama
  branch sebagai acuan pemasangan di produksi.
- Modul tematik pada implementasi pertama (`stunting`, `p3ke*`, `ref_puskesmas`) bersifat contoh dan
  tidak wajib bagi instansi lain.
- Perubahan yang memengaruhi basis data disertai berkas migrasi di `sql/`; jalankan sesuai urutan yang
  dicatat admin instansi.

## Kredit

- **Pencipta / pemegang hak cipta:** Wibisono Sastrodiwiryo (Cyber Gov Labs; E-Government Research Lab,
  Universitas Indonesia).
- **Kontribusi personel:** Rizky Fathurahman ([@rizky172](https://github.com/rizky172)).
- **Kontribusi agen:** `gov3code`, `Agen Sandbox`, `Agen Pesut` — tercatat sebagai author commit.
- Sebagian kode, dokumentasi, dan pengujian disusun dengan bantuan alat AI generatif; lihat bagian
  *Pernyataan penggunaan AI* pada `README.md`.
