# Rinal Trans

Website informasi layanan dan katalog armada sewa mobil **RINAL TRANS** (melayani area Surabaya, Sidoarjo, Bandara Juanda, dan sekitarnya). Dibangun murni dengan **HTML, CSS, dan JavaScript tanpa framework maupun langkah build**, dengan pemesanan langsung terhubung ke WhatsApp.

**Live Website:** https://rinaltrans.vercel.app/

---

## Fitur Utama

- **Katalog 11 Armada & Pencarian Real-Time:** Menampilkan pilihan kendaraan (*All New Avanza, Innova Reborn, Innova Venturer, Fortuner VRZ, Pajero Sport, Innova Zenix, Innova Zenix Q Hybrid Modellista, Toyota Alphard, Hiace Commuter, Hiace Premio, Hiace Premio Luxury*) beserta kapasitas penumpang, harga harian / *best price*, dan kotak pencarian instan.
- **Pemesanan Otomatis via WhatsApp:** Setiap tombol pesan pada kartu armada dan tombol *floating WhatsApp* otomatis membuka chat WhatsApp dengan template pesan yang sudah mencantumkan nama mobil dan tarifnya.
- **Tema Gelap & Terang Dinamis (`Dark / Light Mode`):** Penggantian tema tidak hanya mengubah skema warna halaman, tetapi juga otomatis menukar foto masing-masing kendaraan (`imgDark` ↔ `imgLight`) agar tetap selaras dengan latar.
- **Halaman Lengkap & Interaktif:** Bagian Beranda (*hero*), Keunggulan Layanan (*Mobil + Driver, Antar-Jemput Bandara, Support 24/7*), Tentang Kami, Testimoni, Tanya Jawab (FAQ) interaktif, animasi masuk `IntersectionObserver`, navbar *auto-hide* saat scroll, latar efek bintang dinamis, dan tombol *scroll-to-top* dengan indikator progres melingkar.

---

## Struktur Proyek

```text
├── index.html      # Struktur seluruh section halaman (Beranda, Tentang, Armada, Testimoni, FAQ, Kontak)
├── style.css       # Styling responsif, tema gelap/terang, animasi, dan tata letak kartu armada
├── script.js       # Data armada (armadaData), pencarian, switcher tema+foto, FAQ, scroll progress & WA
├── car/            # 22 foto kendaraan (1.png–22.png) untuk pasangan tema gelap dan terang
└── img/            # Aset gambar pendukung (foto layanan dan logo/ilustrasi)
```

---

## Menjalankan & Kustomisasi Secara Lokal

Karena tidak membutuhkan proses build, Anda dapat langsung membuka `index.html` di browser atau menjalankan server statis lokal:

```sh
python -m http.server 8080
```

### Mengubah Data Armada atau Nomor WhatsApp
- **Daftar Mobil & Harga:** Edit array `armadaData` di `script.js` (`name`, `price`, `capacityText`, `imgDark`, `imgLight`).
- **Nomor Tujuan WhatsApp:** Ubah variabel `nomorWA` di fungsi `pesanWhatsApp` pada `script.js` serta tautan `https://wa.me/...` di `index.html`.
