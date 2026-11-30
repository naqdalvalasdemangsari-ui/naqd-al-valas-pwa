PAKET PWA NAQD AL VALAS
=======================

ISI
- index.html: pembungkus PWA yang menampilkan aplikasi Google Apps Script.
- manifest.webmanifest: identitas aplikasi untuk instalasi.
- sw.js: service worker untuk menyimpan shell PWA saja.
- icons/: ikon aplikasi.

PENTING
Paket ini adalah lapisan PWA/pembungkus, bukan migrasi backend. Database Google Sheets,
login, hak akses, dan proses transaksi tetap berada di Google Apps Script yang sudah ada.
Konten transaksi dan respons Google Apps Script TIDAK disimpan offline oleh service worker.

LANGKAH PENERAPAN (contoh GitHub Pages)
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru, misalnya naqd-alvalas-pwa.
3. Upload seluruh isi folder (index.html, manifest.webmanifest, sw.js, README, dan folder icons).
4. Buka Settings > Pages pada repository.
5. Pilih Deploy from a branch, pilih branch main dan folder /(root), lalu Save.
6. Tunggu GitHub memberikan alamat HTTPS Pages.
7. Buka alamat HTTPS tersebut di Android Chrome atau iPhone Safari.

INSTALASI
Android: buka alamat Pages di Chrome > menu ⋮ > Install app atau Tambahkan ke layar utama.
iPhone: buka alamat Pages di Safari > Share > Add to Home Screen.

CATATAN KOMPATIBILITAS
Pembungkus ini menggunakan iframe ke Google Apps Script. Kode Apps Script yang tersimpan
di Library sebelumnya mengizinkan framing (ALLOWALL), tetapi perilaku login/cookie di
browser tertentu tetap perlu diuji di Android dan iPhone. Jika login Google atau penyimpanan
sesi dibatasi oleh browser, solusi produksi terbaik adalah memindahkan antarmuka PWA ke
hosting yang sama dan menghubungkannya ke backend dengan API yang dirancang khusus.
Jangan menghapus atau mengganti deployment Apps Script yang sekarang saat uji coba.

KEAMANAN
Jangan masukkan password ke file HTML, manifest, atau repository. Pastikan akses Web App
Google Apps Script disetel sesuai kebijakan akun dan pengguna aplikasi.
