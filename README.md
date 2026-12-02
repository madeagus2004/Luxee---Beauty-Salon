# Luxee - Beauty Salon# Luxee Beauty Salon

Luxee Beauty Salon adalah website profil salon kecantikan wanita di Kuta, Bali. Melalui beranda berbahasa Inggris, pengunjung bisa melihat pilihan perawatan dan harganya, memperbesar foto galeri, mengenal tim salon, serta menemukan informasi kontak.

## Fitur beranda

- Layanan dan harga: Bagian _Our Services_ menjelaskan enam perawatan, yaitu Haircut, Makeup, Manicure, Pedicure, Massage, dan Skin Care. Bagian _Pricing_ menampilkan harga masing-masing dalam dolar.
- Galeri: Enam foto dapat diperbesar dengan mengeklik ikon mata pada foto.
- Profil dan ulasan: Bagian _About Us_ memperkenalkan salon, diikuti profil empat anggota tim dan carousel testimoni pelanggan.
- Navigasi responsif: Menu menyesuaikan ukuran layar. Saat halaman digulir, tombol kembali ke atas memudahkan pengunjung kembali ke awal.
- Carousel pembuka: Gambar berganti otomatis dan bisa digeser menggunakan tombol panah.

## Menjalankan proyek secara lokal

Siapkan Python 3 dan buka terminal di folder yang berisi `index.html`. Pastikan folder `css/`, `js/`, `img/`, dan `lib/` berada di sebelah file tersebut, lalu jalankan server lokal.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Buka [http://127.0.0.1:8000/](http://127.0.0.1:8000/) di browser. Tekan `Ctrl+C` di terminal untuk menghentikan server. Proyek menggunakan HTML, CSS, dan JavaScript statis sehingga bisa dijalankan tanpa proses build. Koneksi internet diperlukan untuk memuat dependensi CDN, termasuk jQuery, JavaScript Bootstrap, font, dan ikon.

## Struktur proyek dan panduan edit

| Lokasi                  | Isi dan kegunaan                                                                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `index.html`            | Konten beranda, menu, kontak, layanan, harga, galeri, tim, dan testimoni. Untuk mengubah harga, cari komentar `<!-- Pricing Start -->`. |
| `css/style.css`         | Gaya khusus salon, termasuk tipografi, tombol, tampilan responsif, dan posisi tombol kembali ke atas.                                   |
| `css/bootstrap.min.css` | Stylesheet Bootstrap lokal untuk grid, komponen, dan kelas utilitas.                                                                    |
| `js/main.js`            | Pengaturan carousel, animasi saat menggulir, penghitung angka, dan tombol kembali ke atas.                                              |
| `img/`                  | Logo, favicon, dan foto yang dirujuk halaman. Jika mengganti nama foto galeri, sesuaikan `src` gambar dan `href` Lightbox.              |
| `lib/`                  | Dependensi lokal untuk animasi dan interaksi, termasuk Owl Carousel, Lightbox, WOW.js, Animate.css, Easing, Waypoints, dan Counter-Up.  |

Menu navigasi merujuk ke halaman HTML terpisah seperti `about.html`, `service.html`, `price.html`, dan `contact.html`. Sertakan file tujuan tersebut saat membagikan atau menerbitkan proyek agar tautannya dapat dibuka.
