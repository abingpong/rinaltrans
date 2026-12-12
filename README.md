# Rinal Trans

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Overview

**Rinal Trans** is a static service showcase and fleet catalog website for the **RINAL TRANS** car rental service (serving Surabaya, Sidoarjo, Juanda Airport, and surrounding areas). Built with pure **HTML, CSS, and vanilla JavaScript** with **zero framework or build step**, featuring one-click booking directly via WhatsApp.

**Live Website:** https://rinaltrans.vercel.app/

### Key Features

- **11-Vehicle Fleet Catalog & Instant Search:** Displays available vehicles (*All New Avanza, Innova Reborn, Innova Venturer, Fortuner VRZ, Pajero Sport, Innova Zenix, Innova Zenix Q Hybrid Modellista, Toyota Alphard, Hiace Commuter, Hiace Premio, Hiace Premio Luxury*) with passenger capacity, daily rates / *best price* labels, and real-time search (`#searchInput`).
- **Pre-Filled WhatsApp Booking:** Every fleet card button and floating WhatsApp button opens a chat with a pre-filled message containing the selected car name and price.
- **Dynamic Dark / Light Theme (`imgDark` ↔ `imgLight`):** Toggling themes updates not only the color palette, but also swaps each car's photo asset to match the dark or light background.
- **Interactive Landing Experience:** Includes Hero, Services (*Car + Driver, Airport Shuttle, 24/7 Support*), About Us, Testimonials, expandable FAQ accordion, `IntersectionObserver` scroll-reveal animations, auto-hiding navbar, starfield background effect, and circular-progress scroll-to-top button.

### Project Structure

```text
├── index.html      # Page sections (Home, About, Fleet, Testimonials, FAQ, Contact)
├── style.css       # Responsive layout, dark/light theme tokens, animations & fleet cards
├── script.js       # Fleet data (armadaData), search, theme+image switcher, FAQ & WA redirect
├── car/            # 22 vehicle photos (1.png–22.png) paired for dark and light modes
└── img/            # Supporting service and branding images
```

### Local Run & Customization

Open `index.html` directly in a browser or start a local static server:

```sh
python -m http.server 8080
```

- **Edit Fleet / Pricing:** Update the `armadaData` array in `script.js` (`name`, `price`, `capacityText`, `imgDark`, `imgLight`).
- **Edit WhatsApp Number:** Update `nomorWA` inside `pesanWhatsApp` in `script.js` and the `https://wa.me/...` links in `index.html`.

---

## Bahasa Indonesia

### Gambaran Umum

Website informasi layanan dan katalog armada sewa mobil **RINAL TRANS** (melayani area Surabaya, Sidoarjo, Bandara Juanda, dan sekitarnya). Dibangun murni dengan **HTML, CSS, dan JavaScript tanpa framework maupun langkah build**, dengan pemesanan langsung terhubung ke WhatsApp.

**Live Website:** https://rinaltrans.vercel.app/

### Fitur Utama

- **Katalog 11 Armada & Pencarian Real-Time:** Menampilkan pilihan kendaraan (*All New Avanza, Innova Reborn, Innova Venturer, Fortuner VRZ, Pajero Sport, Innova Zenix, Innova Zenix Q Hybrid Modellista, Toyota Alphard, Hiace Commuter, Hiace Premio, Hiace Premio Luxury*) beserta kapasitas penumpang, harga harian / *best price*, dan kotak pencarian instan.
- **Pemesanan Otomatis via WhatsApp:** Setiap tombol pesan pada kartu armada dan tombol *floating WhatsApp* otomatis membuka chat WhatsApp dengan template pesan yang sudah mencantumkan nama mobil dan tarifnya.
- **Tema Gelap & Terang Dinamis (`Dark / Light Mode`):** Penggantian tema tidak hanya mengubah skema warna halaman, tetapi juga otomatis menukar foto masing-masing kendaraan (`imgDark` ↔ `imgLight`) agar tetap selaras dengan latar.
- **Halaman Lengkap & Interaktif:** Bagian Beranda (*hero*), Keunggulan Layanan (*Mobil + Driver, Antar-Jemput Bandara, Support 24/7*), Tentang Kami, Testimoni, Tanya Jawab (FAQ) interaktif, animasi masuk `IntersectionObserver`, navbar *auto-hide* saat scroll, latar efek bintang dinamis, dan tombol *scroll-to-top* dengan indikator progres melingkar.

### Menjalankan & Kustomisasi Secara Lokal

Karena tidak membutuhkan proses build, Anda dapat langsung membuka `index.html` di browser atau menjalankan server statis lokal:

```sh
python -m http.server 8080
```

- **Daftar Mobil & Harga:** Edit array `armadaData` di `script.js` (`name`, `price`, `capacityText`, `imgDark`, `imgLight`).
- **Nomor Tujuan WhatsApp:** Ubah variabel `nomorWA` di fungsi `pesanWhatsApp` pada `script.js` serta tautan `https://wa.me/...` di `index.html`.
