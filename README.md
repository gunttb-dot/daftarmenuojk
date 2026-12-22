# Daftar Menu Ojek Malangbong

Website menu digital sederhana. Pelanggan bisa memilih menu dan mengirim pesanannya ke WhatsApp.

## Menerbitkan website dengan GitHub Pages

1. Pastikan perubahan `index.html` sudah masuk ke branch utama repository (biasanya `main`).
2. Buka repository di GitHub, pilih **Settings** → **Pages**.
3. Di bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` (atau branch yang berisi website) dan folder `/(root)`, lalu tekan **Save**.
5. Tunggu beberapa menit. Alamat website akan muncul di halaman **Settings → Pages**. Untuk repository ini biasanya `https://gunttb-dot.github.io/daftarmenuojk/`.

Setelah mengubah website, simpan perubahan ke branch yang dipakai GitHub Pages agar versi online ikut diperbarui.

## Mengatur menu dan menerima pesanan

- Tekan **Pengaturan** di kanan atas, lalu masukkan PIN Owner. PIN awal: `252525`.
- Di **Pengaturan Toko & WA**, ubah nama usaha, slogan, dan nomor WhatsApp penerima. Gunakan kode negara, tanpa tanda `+` (contoh `62812...`).
- Untuk mengelola daftar, tekan **Tambah Menu Baru**. Isi nama, kategori, daftar item beserta harga, foto, dan status ketersediaan. Gunakan tombol edit atau **Tandai Habis** pada kartu menu untuk mengubah menu yang sudah ada.
- Pelanggan memilih menu, membuka keranjang, mengisi nama dan meja/alamat, lalu menekan **Kirim Pesanan via WhatsApp**.
- Gunakan **Backup JSON** untuk menyimpan salinan data menu. Simpan file backup di tempat aman.

## Catatan penting

Website ini statis dan menyimpan perubahan menu di penyimpanan browser/perangkat yang dipakai. Perubahan Owner tidak otomatis dibagikan ke browser pelanggan lain. PIN Owner juga hanya pengunci tampilan di sisi browser, bukan sistem keamanan untuk menyimpan informasi rahasia.
