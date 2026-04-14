# 🎡 SpinWheel

Aplikasi spin wheel interaktif berbasis HTML murni untuk pengundian pemenang secara acak maupun terprioritas. Tidak perlu instalasi, tidak perlu server — cukup buka file HTML di browser.

---

## ✨ Fitur

- **Spin wheel animasi** dengan efek suara, partikel, dan glow
- **Mode random** — pemenang dipilih secara acak setiap putaran
- **Mode prioritas** — tentukan siapa yang menang di urutan tertentu, sisanya tetap random
- **Urutan pemenang terbalik** — pemenang ke-N keluar duluan, juara 1 keluar terakhir
- **Grand finale** — animasi perayaan khusus saat juara pertama diumumkan
- **Hasil pemenang** ditampilkan di panel kanan secara real-time
- **Salin hasil** ke clipboard dengan satu klik
- Berjalan 100% offline, tidak ada dependency eksternal

---

## 🚀 Cara Pakai

1. Download atau clone repo ini
2. Buka file `SpinWheel.html` di browser (Chrome/Firefox/Edge)
3. Isi daftar nama di panel kiri, satu nama per baris
4. Set jumlah pemenang yang diinginkan
5. Klik **Terapkan Nama**
6. Klik **PUTAR!** dan tunggu hasilnya

---

## 🎯 Fitur Prioritas Menang

Fitur ini tersembunyi agar tampilan tetap bersih. Untuk mengaksesnya:

1. **Klik logo `🎡 SpinWheel`** di navbar kiri atas
2. Panel **Prioritas Menang** akan muncul di atas pengaturan
3. Masukkan nama-nama yang ingin diprioritaskan, satu per baris
4. Klik logo lagi untuk menyembunyikan panel (nama tetap tersimpan)

### Aturan Prioritas

| Kondisi | Hasil |
|---|---|
| Prioritas kosong | Semua putaran random |
| Prioritas 2, pemenang 3 | Putaran 1 random (rank 3), putaran 2 & 3 sesuai prioritas |
| Prioritas = jumlah pemenang | Semua putaran sesuai urutan prioritas |
| Nama prioritas tidak ada di daftar | Nama tersebut diabaikan, digantikan random |
| Prioritas lebih banyak dari jumlah pemenang | Muncul peringatan, spin diblokir |

> **Catatan urutan:** Nama paling atas di daftar prioritas = **Juara 1** (keluar terakhir). Nama paling bawah = keluar duluan.

---

## 🖥️ Tampilan

```
┌─────────────────┬──────────────────────┬──────────────┐
│   ⚙ Pengaturan  │                      │ 🏆 Pemenang  │
│                 │     🎡 Spin Wheel     │              │
│  Daftar Nama    │                      │  1. Alex     │
│  Jumlah Pemenang│       [PUTAR!]       │  2. Coki     │
│                 │                      │  3. Budi     │
│  [Terapkan]     │                      │              │
│  [Reset]        │                      │  [Salin]     │
└─────────────────┴──────────────────────┴──────────────┘
```

---

## 📋 Cara Kerja Popup Pemenang

Setiap kali spin berhenti:

1. **Popup muncul** menampilkan nama pemenang dan nomor urutnya
2. Klik **Lanjut ➜** lalu konfirmasi **Ya, Lanjut** untuk menghapus nama dari wheel dan lanjut ke putaran berikutnya
3. Saat **Juara 1** keluar → popup berubah menjadi **Grand Finale** dengan animasi perayaan penuh dan tombol **🎊 Selesai!**

---

## 🛠️ Teknologi

- HTML5 Canvas (render wheel)
- Web Audio API (efek suara tick & reveal)
- CSS3 Animations & Transitions
- Vanilla JavaScript — tanpa framework, tanpa library

---

## 📁 Struktur File

```
spinwheel/
└── SpinWheel.html   # Seluruh aplikasi dalam satu file
```

---

## 📄 Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.
