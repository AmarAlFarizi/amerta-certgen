# Amerta CertGen v1.0 — Vercel ready

Website statis, tanpa backend, database, API, CDN, atau npm install. Logo resmi Amerta Media (PNG transparan yang dioptimalkan menjadi 292 × 300 piksel) disertakan pada `assets/logo-amerta.png` (PNG transparan), otomatis tampil di header, preview dan PDF dua halaman. Tanda tangan dan stempel disimpan sebagai Blob di IndexedDB browser; tidak diunggah ke server. Data peserta tetap di RAM, hilang saat refresh. Aset lokal berlaku pada origin (domain/protokol/port) dan profil browser yang sama; dapat hilang saat data situs dihapus atau browser membatasi penyimpanan. Gunakan profil admin tepercaya.

## Deploy ke Vercel
1. Ekstrak ZIP. Buat repository GitHub baru, masukkan seluruh isi folder (index.html harus berada pada root).
2. Vercel → Add New Project → Import repository tersebut.
3. Framework Preset: Other; Root Directory: `.`; Build Command dan Install Command: kosong; Output Directory: `.`. Konfigurasi sudah disertakan pada `vercel.json`.
4. Deploy. Gunakan domain produksi yang sama agar IndexedDB tetap tersedia.

Alternatif lokal: jalankan `python3 -m http.server 8000` dari folder project dan buka http://localhost:8000. Jangan membuka via file:// karena kebijakan origin browser dapat mencegah akses aset atau IndexedDB.

## Penggunaan
- Impor CSV Google Form atau tambah manual; periksa mapping, koreksi nama dan gelar, serta duplikat.
- Atur nomor seri dan identitas acara. Logo permanen; unggah PNG tanda tangan direktur, narasumber dan stempel. Aset ini bisa dihapus dari browser melalui tombol pada panel aset. Nama direktur perlu diisi sendiri.
- Konfirmasi materi dan pembagian 4/6/10 JP (nilai contoh yang dapat diedit). Total wajib 20 JP.
- Preview kedua halaman; unduh PDF satuan atau ZIP untuk seluruh peserta (maksimum 50, target 30).

## Batasan dan keamanan
- Parser CSV dan generator PDF vektor internal (WinAnsi), JSZip lokal; bukan PapaParse/pdf-lib/fontkit. Karakter non-WinAnsi ditolak saat ekspor. Fitur lain tetap mengikuti versi sebelumnya.
- Koneksi internet diperlukan untuk membuka situs Vercel, tetapi setelah aplikasi dan aset termuat ekspor bisa dilakukan offline. Tidak ada service worker untuk reload offline.
- Website publik bukan akses khusus admin. Gunakan deployment protection yang tersedia pada akun Vercel bila perlu membatasi pengguna. Tanda tangan/stempel jangan dimasukkan ke repo atau assets publik. File PDF hasil ekspor sendiri mengandung gambar tanda tangan/stempel, bukan tanda tangan kriptografis.
- Vercel belum dideploy dari lingkungan ini. Gunakan akun Anda untuk deploy.
