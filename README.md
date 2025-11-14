# Phone Tracker - Website Prototype Google Maps untuk Melacak Nomor Telepon

Website prototype untuk melacak dan menyimpan lokasi kontak dengan nomor telepon menggunakan peta interaktif.

## 🚀 Fitur Utama

- **Peta Interaktif**: Menggunakan Leaflet untuk menampilkan peta dengan marker lokasi
- **Manajemen Kontak**: Tambah, lihat, dan hapus kontak dengan informasi lengkap
- **Lokasi di Peta**: Klik pada peta untuk memilih lokasi kontak
- **Pencarian**: Cari kontak berdasarkan nama atau nomor telepon
- **Local Storage**: Data kontak tersimpan di browser
- **Responsive Design**: Tampilan modern dan responsif dengan Tailwind CSS
- **Marker Popup**: Klik marker untuk melihat detail kontak

## 🛠️ Teknologi

- **React** - Framework JavaScript
- **Tailwind CSS** - Styling modern dan responsif
- **Leaflet & React-Leaflet** - Peta interaktif
- **OpenStreetMap** - Tile layer untuk peta
- **Local Storage** - Penyimpanan data lokal

## 📦 Instalasi

```bash
cd phone-tracker
npm install
```

## 🚀 Menjalankan Aplikasi

### Development Mode
```bash
npm start
```
Aplikasi akan berjalan di `http://localhost:3000`

### Production Build
```bash
npm run build
```

## 📱 Cara Menggunakan

1. **Tambah Kontak Baru**:
   - Klik tombol "+ Tambah Kontak"
   - Isi form dengan nama, nomor telepon, dan alamat
   - Klik pada peta untuk memilih lokasi
   - Klik "Simpan Kontak"

2. **Lihat Kontak**:
   - Daftar kontak muncul di sidebar kiri
   - Klik kontak untuk melihat highlight
   - Marker akan muncul di peta

3. **Lihat Detail di Peta**:
   - Klik marker di peta untuk melihat popup dengan detail kontak
   - Popup menampilkan nama, nomor, alamat, dan koordinat

4. **Cari Kontak**:
   - Gunakan search box untuk mencari berdasarkan nama atau nomor
   - Hasil pencarian akan difilter secara real-time

5. **Hapus Kontak**:
   - Klik icon trash (🗑️) pada kontak yang ingin dihapus
   - Konfirmasi penghapusan

## 📂 Struktur Project

```
phone-tracker/
├── public/
│   └── index.html
├── src/
│   ├── App.js          # Komponen utama aplikasi
│   ├── index.css       # Tailwind CSS imports
│   └── index.js        # Entry point
├── tailwind.config.js  # Konfigurasi Tailwind
├── postcss.config.js   # Konfigurasi PostCSS
└── package.json
```

## 🎨 Fitur UI/UX

- **Gradient Background**: Desain modern dengan gradient blue-indigo
- **Card Design**: Kontak ditampilkan dalam card yang clean
- **Hover Effects**: Interaksi smooth dengan hover states
- **Shadow & Borders**: Depth dengan shadow dan border yang tepat
- **Icons**: SVG icons untuk visual yang lebih baik
- **Color Coding**: Warna konsisten untuk status dan actions
- **Responsive Layout**: Grid layout yang adaptif untuk mobile dan desktop

## 💾 Data Storage

Data kontak disimpan di browser menggunakan Local Storage dengan struktur:
```javascript
{
  id: timestamp,
  name: "Nama Kontak",
  phone: "08xxxxxxxxxx",
  address: "Alamat Lengkap",
  location: {
    lat: -6.xxxx,
    lng: 106.xxxx
  },
  createdAt: "ISO timestamp"
}
```

## 🗺️ Peta

- **Default Center**: Jakarta, Indonesia (-6.2088, 106.8456)
- **Zoom Level**: 12
- **Tile Provider**: OpenStreetMap
- **Marker**: Default Leaflet marker dengan popup custom

## 📝 Catatan

- Data tersimpan di browser (Local Storage), tidak ada backend
- Marker menggunakan koordinat yang dipilih dari klik peta
- Aplikasi fully client-side, tidak memerlukan server
- Cocok untuk prototype dan demo

## 🎯 Testing

Aplikasi telah ditest dengan:
- ✅ Tambah kontak dengan lokasi
- ✅ Tampilan marker di peta
- ✅ Popup informasi kontak
- ✅ Pencarian kontak
- ✅ Seleksi kontak
- ✅ Build production berhasil
- ✅ Responsive design

## 🚀 Deployment

Untuk deploy aplikasi:

1. Build production:
```bash
npm run build
```

2. Deploy folder `build/` ke hosting pilihan:
   - Vercel
   - Netlify
   - GitHub Pages
   - Firebase Hosting

## 📄 License

MIT License - Bebas digunakan untuk keperluan apapun.

---

**Dibuat dengan ❤️ menggunakan React, Tailwind CSS, dan Leaflet**
