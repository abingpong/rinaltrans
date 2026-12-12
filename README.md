# Rinal Trans

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

## English

Rinal Trans is a static car rental website and fleet catalog for RINAL TRANS, serving Surabaya, Sidoarjo, Juanda Airport, and nearby cities. It uses plain HTML, CSS, and JavaScript with no build step, sending booking requests straight to WhatsApp.

Live site: https://rinaltrans.vercel.app/

### Features

- Searchable catalog of 11 vehicles (All New Avanza, Innova Reborn, Innova Venturer, Fortuner VRZ, Pajero Sport, Innova Zenix, Innova Zenix Q Hybrid Modellista, Toyota Alphard, Hiace Commuter, Hiace Premio, and Hiace Premio Luxury) showing passenger capacity, daily rates or best price labels, and live search filtering via `#searchInput`.
- Automatic WhatsApp booking links on every vehicle card and floating WhatsApp button that fill in the car name and rate before opening chat.
- Dark and light theme toggle that updates page colors and swaps each vehicle photo between `imgDark` and `imgLight` assets so cars stay readable against the background.
- Service highlights (Car with Driver, Airport Shuttle, 24/7 Support), About section, testimonials, FAQ accordion, scroll reveal animations (`IntersectionObserver`), auto hiding navbar, starfield background, and a circular scroll progress button back to the top.

### Project layout

```text
├── index.html      # Home, About, Fleet, Testimonials, FAQ, and Contact sections
├── style.css       # Responsive styles, theme colors, animations, and fleet cards
├── script.js       # Fleet data (armadaData), search, theme photo swap, FAQ, WhatsApp links
├── car/            # 22 car photos (1.png to 22.png) for dark and light themes
└── img/            # Supporting service and brand images
```

### Local run and edits

Open `index.html` in any browser, or run a local static server:

```sh
python -m http.server 8080
```

To edit the vehicles or rates, update `armadaData` in `script.js` (`name`, `price`, `capacityText`, `imgDark`, `imgLight`). To change the destination WhatsApp number, update `nomorWA` in `pesanWhatsApp` inside `script.js` and the `https://wa.me/...` links in `index.html`.

---

## Bahasa Indonesia

Rinal Trans adalah website profil layanan dan katalog armada sewa mobil untuk RINAL TRANS yang melayani Surabaya, Sidoarjo, Bandara Juanda, dan sekitarnya. Situs ini dibuat dengan HTML, CSS, dan JavaScript tanpa framework atau proses build, dengan pemesanan langsung lewat WhatsApp.

Alamat situs: https://rinaltrans.vercel.app/

### Fitur utama

- Katalog 11 armada dengan pencarian langsung lewat `#searchInput`, mencakup All New Avanza, Innova Reborn, Innova Venturer, Fortuner VRZ, Pajero Sport, Innova Zenix, Innova Zenix Q Hybrid Modellista, Toyota Alphard, Hiace Commuter, Hiace Premio, dan Hiace Premio Luxury lengkap dengan kapasitas penumpang dan tarif harian.
- Pemesanan otomatis ke WhatsApp dari setiap kartu mobil dan tombol WhatsApp mengambang, dengan isi pesan yang sudah mencantumkan nama kendaraan serta tarifnya.
- Pengaturan tema gelap dan terang yang juga menukar foto tiap mobil antara `imgDark` dan `imgLight` agar tetap kontras dengan latar halaman.
- Bagian layanan (Mobil dengan Driver, Antar Jemput Bandara, Layanan 24/7), Tentang Kami, testimoni, tanya jawab (FAQ) model akordeon, animasi masuk saat digulir (`IntersectionObserver`), navbar yang bersembunyi otomatis saat idle, latar efek bintang, dan tombol kembali ke atas dengan cincin progres gulir.

### Menjalankan dan mengubah data di lokal

Karena berupa situs statis, buka langsung `index.html` di browser atau jalankan `python -m http.server 8080`. Untuk mengubah daftar mobil dan harga, edit array `armadaData` di `script.js`. Untuk mengganti nomor tujuan WhatsApp, ubah variabel `nomorWA` di `script.js` serta tautan `https://wa.me/...` di `index.html`.
