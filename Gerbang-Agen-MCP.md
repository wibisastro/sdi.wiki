# Gerbang Agen MCP

Portal SDI dapat dioperasikan oleh **agen AI** atas nama pengguna yang sedang login. Komponennya dua:

1. **Modul `agen`** pada aplikasi ini — menerima permintaan penukaran identitas dari simpul MCP dan
   membuka sesi portal untuk identitas tersebut.
2. **Server MCP `gov3sdi`** — [github.com/wibisastro/gov3sdi](https://github.com/wibisastro/gov3sdi) —
   yang menyediakan perkakas (`sdi_<modul>` per MVC dan perkakas komposit) untuk agen.

## Cara kerja singkat

- Agen memanggil server MCP; server menukar identitas pengguna (dari simpul percakapan) ke portal
  memakai rahasia bersama.
- Sesi portal yang dihasilkan membatasi agen pada hak akses akun tersebut: agen tidak bisa lebih dari
  yang boleh dilakukan akun itu di portal.
- Perkakas mengikuti nama modul: `sdi_daftardata`, `sdi_metadata`, `sdi_perdataset`, dan seterusnya,
  ditambah perkakas komposit untuk alur yang melintasi beberapa modul.

## Konfigurasi

- Rahasia gerbang: `SDI_AGEN_SECRET` atau `xml/agen.secret` pada server portal; nilai yang sama dipakai
  server MCP.
- Uji cepat: `GET /sdi/agen/ping` pada portal.

## Keterbatasan

- Agen bekerja dalam sesi ber-identitas; akses anonim tetap ditolak.
- Perkakas hanya memanggil modul yang tersedia pada instansi tersebut.
- Tindakan tulis (entri, ubah, telaah) tercatat seperti tindakan pengguna di portal.
