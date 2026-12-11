# Bantuan dan Galat

## Login

| Gejala | Penyebab umum | Tindakan |
|---|---|---|
| Diminta login terus-menerus | sesi SSO kedaluwarsa atau domain portal tidak satu lingkup dengan SSO | login ulang di `beo.gov3.id`; periksa pemetaan domain → app pada server |
| Login berhasil tapi menu kosong | akun belum punya penugasan OPD/wilayah | pengelola menambahkan penugasan pada `penugasan` |
| Lupa password | — | pemulihan password ada di SSO Beo, bukan di aplikasi SDI |

## Daftar & entri data

| Gejala | Penyebab umum | Tindakan |
|---|---|---|
| Dataset tidak muncul di daftar | belum ditugaskan ke instansi/wilayah pada konteks bilah atas | ganti konteks Wilayah/Instansi; minta penugasan |
| Form ubah kosong | baris data tidak ikut termuat (perubahan pada paginasi/penyaring) | muat ulang daftar; bila berulang, catat nomor tiket dan modulnya |
| Entri massal gagal | ukuran berkas atau jumlah sel melewati batas; baris tanpa kunci | pecah berkas; pastikan setiap baris punya kunci dataset |
| Rekap tidak berubah | kolom rekap bukan rumus | atur kolom sebagai rumus pada satuan |

## Spasial

| Gejala | Penyebab umum | Tindakan |
|---|---|---|
| KML gagal tampil | berkas tidak sesuai yang didukung atau tautan berkas salah | unggah ulang; periksa nama berkas dan tautannya |
| Layer tidak muncul pada peta | telaah Pembina Spasial belum disetujui | selesaikan telaah lebih dulu |

## Galat teknis

| Kode/Gejala | Arti |
|---|---|
| `401` | tidak ada sesi; login atau tukar identitas agen belum benar |
| `403` | akun tidak berhak atas modul/aksi itu |
| `404` pada rute modul | rute tidak ada di `xml/route.xml` atau modul tidak dipasang |
| `500` saat membuka tabel | galat pemrosesan baris/kolom; periksa log server dan berkas `view/<modul>/readme.md` |
| Unduhan rusak/berisi teks PHP | diagnostik PHP ikut tercetak; periksa `display_errors` pada server produksi |

## Bila memakai agen AI

Galat dari perkakas MCP dijelaskan pada balasan agen. Periksa: identitas akun yang dipakai, instansi
pada konteks, dan apakah modul tersedia pada instansi itu.
