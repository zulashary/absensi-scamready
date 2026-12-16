# Riwayat Versi Halaman Absensi Scam Ready ASEAN

Nomor versi tampil kecil di bagian bawah halaman, di bawah logo Kaizen.
Cara cek update sudah masuk ke domain: buka https://absensi.kaizenimpact.org/ dan https://absensi-scamready.vercel.app/,
bandingkan angka versinya dengan versi teratas di file ini. Halaman tanpa angka versi = versi 1.0.0 atau lebih lama.

Aturan penomoran:
- Perbaikan kecil (teks, tampilan, bug): angka terakhir naik, contoh 1.1.0 ke 1.1.1
- Fitur atau aturan baru: angka tengah naik, contoh 1.1.0 ke 1.2.0
- Setiap perubahan index.html wajib menaikkan VERSI, TGL_VERSI, dan meta version di index.html

## 1.1.0 (16 Des 2026)
- Post-test jadi syarat sertifikat: halaman sukses absensi menampilkan kotak "Langkah berikutnya: isi post-test" (PR #5)
- Nomor versi tampil di bagian bawah halaman (masukan tim IT Kaizen)

## 1.0.0 (sampai 6 Des 2026)
Versi sebelum ada penanda versi. Isinya:
- Form absensi di Vercel memanggil Apps Script lewat doPost, aman untuk HP multi-akun Google (3 Nov 2026)
- Kirim ulang otomatis + nomor kiriman, tahan 100 kiriman bersamaan (PR #1)
- Logo program di halaman absensi (PR #2)
- Sesi siswa: narasi siswa dan tolak nama bergelar (PR #3)
- Sesi guru: tolak usia 17 ke bawah (PR #4)
