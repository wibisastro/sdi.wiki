# Mulai dan Akun

## Login

Aplikasi tidak punya basis data akun sendiri. Login memakai **SSO Beo** (`beo.gov3.id`) — satu akun
untuk seluruh layanan `*.gov3.id` instansi. Setelah login, aplikasi membaca akun dari sesi dan
menentukan hak aksesnya dari pencatatan keanggotaan di aplikasi (member, penugasan OPD, penugasan
wilayah).

Alamat portal:

| Instansi | Portal |
|---|---|
| Kabupaten Sumenep | `https://sumenepkab.gov3.id` |
| Kabupaten Kutai Kartanegara | `https://becik.kukarkab.go.id` |

Rute bawaan dari kerangka kerja: `/{app}/login`, `/{app}/logout`, `/{app}/profile`, `/{app}/signup`.

## Setelah login

1. Pilih **Wilayah** dan **Instansi** pada bilah atas — konteks ini menentukan data dan menu yang tampil.
2. Peran akun menentukan menu yang boleh dibuka. Lihat [Peran dan Hak Akses](Peran-dan-Hak-Akses).
3. Data yang belum ditugaskan ke instansi Anda tidak muncul di daftar entri, walau ada di katalog publik.

## Lupa password

Dilakukan pada akun SSO Beo, bukan pada aplikasi SDI. Gunakan alur pemulihan password di `beo.gov3.id`,
lalu login ulang ke portal.

## Akun baru

Pencatatan anggota dan penugasannya dilakukan pengelola (webmaster) di modul `member`, `penugasan`,
dan `datamember`. Lihat [Panduan per Modul](Panduan-per-Modul).
