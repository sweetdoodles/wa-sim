# Simulator Chat WA iOS

Website simulasi chat bergaya WhatsApp iOS untuk keperluan video atau tugas. Isinya **satu file HTML** (`wa-sim.html`) tanpa backend, tanpa database, dan tanpa dependensi eksternal, jadi sangat mudah di-hosting.

update

## Fitur

- Tampilan WhatsApp iOS (dark/light), jam di setiap bubble, dan centang terkirim/terbaca
- Tambah banyak kontak
- Skenario balasan otomatis: atur pengirim, jenis pesan, lama mengetik, jeda, dan jam
- Jenis pesan: teks, video, file, link, pesan suara
- Mode layar penuh, responsif di HP, tablet, dan laptop

## Cara pakai (lokal)

1. Simpan file `wa-sim.html`.
2. Klik dua kali untuk membuka di browser. Selesai.

Tidak perlu install apa pun.

## Cara agar bisa diakses banyak orang

Karena hanya satu file statis, cukup taruh di hosting statis gratis. Ganti nama file menjadi **`index.html`** dulu agar alamat webnya langsung terbuka.

### Opsi 1: Netlify Drop (paling cepat, tanpa akun Git)

1. Buat folder baru, masukkan `index.html`.
2. Buka <https://app.netlify.com/drop> lalu seret folder itu ke halaman tersebut.
3. Kamu langsung dapat link publik seperti `https://nama-acak.netlify.app`.
4. Buat akun Netlify (gratis) agar situsnya tidak terhapus otomatis, lalu ubah nama subdomain di *Site settings*.

### Opsi 2: GitHub Pages

1. Buat repository baru di GitHub, misalnya `wa-sim`.
2. Upload `index.html` ke repository itu.
3. Buka **Settings → Pages**.
4. Pada *Build and deployment*, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1-2 menit. Link-nya: `https://USERNAME.github.io/wa-sim/`

### Opsi 3: Vercel atau Cloudflare Pages

1. Upload project ke GitHub (seperti opsi 2).
2. Buka <https://vercel.com> atau <https://pages.cloudflare.com>, lalu pilih **Import / Connect Git repository**.
3. Pilih repository kamu. Framework: **Other / None**, tanpa build command, output directory dikosongkan atau `/`.
4. Klik **Deploy**. Setiap kali kamu push perubahan, situs otomatis diperbarui.

### Opsi 4: Bagikan lewat link Claude

Kalau halaman ini dibuat dan dipublikasikan sebagai artifact di Claude, kamu bisa membagikan link-nya lewat tombol **Share** pada artifact. Secara default link itu hanya bisa dilihat oleh kamu sampai kamu memilih untuk membagikannya.

## Domain sendiri (opsional)

Netlify, Vercel, Cloudflare Pages, dan GitHub Pages semuanya mendukung custom domain gratis (kamu hanya membayar domainnya). Tambahkan domain di pengaturan hosting, lalu arahkan DNS sesuai petunjuk di sana.

## Hal yang perlu diketahui

| Hal | Penjelasan |
|---|---|
| **Data tersimpan di browser masing-masing** | Kontak dan skenario disimpan di `localStorage` perangkat pengguna. Setiap orang yang membuka link punya data sendiri-sendiri, tidak saling terlihat. |
| **Media tidak ikut tersimpan** | Video, audio, file, dan foto profil yang di-upload hilang setelah halaman di-refresh. Upload ulang sebelum merekam. |
| **Layar penuh di iPhone** | Safari iPhone tidak mendukung Fullscreen API. Buka situs, tekan **Share → Add to Home Screen**, lalu buka dari ikon di layar utama agar tampil tanpa bar browser. |
| **Layar penuh di Android/desktop** | Tombol layar penuh di aplikasi bekerja normal (Chrome, Edge, Firefox). |
| **Tidak butuh server** | Tidak ada biaya hosting untuk skala kecil sampai menengah. |

## Tips merekam video

1. Buka situs dari HP, lalu aktifkan layar penuh atau Add to Home Screen.
2. Atur skenario dulu, upload media, lalu tutup panel pengaturan.
3. Nyalakan screen recording, lalu tekan **▶ Putar skenario**. Atur panel pengaturan dari ketukan nama kontak sebelum merekam, supaya tidak terlihat di video.
4. Untuk hasil rapi, aktifkan mode Jangan Ganggu agar tidak ada notifikasi muncul saat merekam.

## Catatan penggunaan

Aplikasi ini dibuat untuk konten fiksi, tugas, dan keperluan video. Jangan dipakai untuk menipu atau meniru percakapan orang sungguhan sebagai bukti palsu.

## Struktur file

```
wa-sim/
├── index.html   # seluruh aplikasi (HTML + CSS + JavaScript)
└── README.md    # dokumen ini
```
