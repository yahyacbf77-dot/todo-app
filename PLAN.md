# Rencana Aplikasi To-Do

HTML, CSS, dan JavaScript biasa, tanpa framework.

## Struktur file
- `index.html`: kerangka halaman (judul, input, tombol, daftar tugas)
- `style.css`: tampilan
- `script.js`: logika tambah, hapus, selesai, dan simpan

## Fitur
- Tambah tugas (tombol "Tambah" atau Enter)
- Hapus tugas
- Tandai selesai atau batalkan (teks dicoret)
- Data tersimpan di localStorage, tidak hilang saat browser ditutup
- Tugas kosong ditolak
- Pesan "Belum ada tugas" saat daftar kosong
- Tampilan rapi di layar HP

## Belum dibuat
- Edit tugas, filter, tenggat waktu, sinkron antar perangkat

## Urutan pengerjaan
1. Kerangka halaman (`index.html`)
2. Tampilan dasar (`style.css`)
3. Fungsi untuk menggambar daftar (`script.js`)
4. Tambah tugas, tolak input kosong
5. Tandai selesai dan hapus
6. Simpan dan muat dari localStorage (data rusak: mulai dari daftar kosong)
7. Rapikan dan uji (termasuk tutup-buka browser dan ukuran HP)
