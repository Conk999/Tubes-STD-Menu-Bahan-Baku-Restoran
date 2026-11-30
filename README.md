# 🍽️ Tubes STD — Menu Masakan & Bahan Baku Restoran

Aplikasi konsol berbasis **C++** untuk mengelola menu masakan dan bahan baku restoran. Dibuat sebagai Tugas Besar mata kuliah **Struktur Data (STD)**, Topik 14 (MLL-02), Telkom University.

Satu menu bisa memakai banyak bahan baku, dan satu bahan baku bisa dipakai di banyak menu. Hubungan *many-to-many* ini dimodelkan dengan **Multi Linked List (MLL)**, sedangkan data menu juga disimpan di **Binary Search Tree (BST)** dengan key nama menu.

> **Status:** 🚧 masih dalam pengerjaan.

---

## 📌 Deskripsi Singkat

Restoran perlu tahu harga modal setiap menu, stok bahan yang tersisa, dan menu mana yang masih bisa dipesan. Program ini membantu hal tersebut:

- Menghitung harga beli bahan baku sesuai takaran resep.
- Mengurangi stok bahan secara otomatis setiap ada penjualan satu porsi menu.
- Mengecek menu yang habis atau tidak bisa dipesan berdasarkan sisa stok.
- Menampilkan menu yang paling sering terjual.

---

## 🧱 Struktur Data

### 1. Multi Linked List (Parent – Relasi – Child)

| Elemen | Isi |
|---|---|
| **Parent** (Menu) | nomor menu, nama menu, kategori, harga jual |
| **Child** (Bahan Baku) | id bahan, nama bahan, satuan, stok, tanggal expired, + satu field tambahan untuk harga bahan |
| **Relasi** (list terpisah) | takaran (satuan), jumlah |

Elemen relasi menyimpan pointer ke parent dan child sehingga satu menu bisa terhubung ke banyak bahan dan sebaliknya.

```
listParent  ──►  [Menu A] ──► [Menu B] ──► ...
                    ▲            ▲
listRelasi  ──►  [relasi] ──► [relasi] ──► ...
                    ▼            ▼
listChild   ──►  [Bahan 1] ──► [Bahan 2] ──► ...
```

### 2. Binary Search Tree (BST)

Menyimpan data menu dengan **key = nama menu**.

---

## ⚙️ Fitur

### Fungsionalitas khusus (Topik 14)
- [ ] Menjumlahkan harga beli setiap bahan baku sesuai takaran resep
- [ ] Mengurangi stok bahan baku otomatis saat transaksi penjualan satu porsi menu
- [ ] Mengecek menu yang habis / tidak bisa dipesan berdasarkan sisa stok
- [ ] Menampilkan menu yang paling sering terjual

### Fungsionalitas umum MLL
- [ ] Insert, delete, dan search untuk parent, child, dan relasi
- [ ] Menampilkan seluruh parent beserta child-nya, dan seluruh child beserta parent-nya
- [ ] Menghitung jumlah child dari parent tertentu dan jumlah parent dari child tertentu

### Fungsionalitas umum BST
- [ ] Insert node berdasarkan key
- [ ] Mencari node berdasarkan key
- [ ] Menghapus node (kasus daun, satu anak, dua anak)
- [ ] Traversal in-order, pre-order, dan post-order
- [ ] Menampilkan nilai minimum, maksimum, tinggi pohon, dan jumlah node

### Fitur tambahan (opsional)
- [ ] Peringatan stok di bawah batas minimum
- [ ] Laporan penjualan menu per periode
- [ ] Mengaitkan tren penjualan menu dengan takaran bahan bakunya

---

## 📐 Batasan Teknis

- ADT dasar list tidak boleh dimodifikasi.
- Tidak boleh ada `break` / `return` di dalam perulangan.
- Semua subprogram berparameter (tanpa variabel global) dan dilengkapi **I.S. / F.S.**
- Library yang dipakai hanya untuk I/O, string, boolean, dan random number.

---

## 📁 Struktur Folder

```
Tubes/
├── Tubes.h      # Deklarasi struct, tipe, dan prototype fungsi
├── Tubes.cpp    # Implementasi fungsi
├── main.cpp     # Program utama / menu
└── Tubes.cbp    # File project Code::Blocks
```

---

## ▶️ Cara Menjalankan

**Pakai Code::Blocks**
1. Buka file `Tubes.cbp`.
2. Pilih target **Debug** atau **Release**.
3. Build and Run (`F9`).

**Pakai terminal (g++)**
```bash
g++ -Wall main.cpp Tubes.cpp -o Tubes
./Tubes          # Linux / macOS
Tubes.exe        # Windows
```

---

## 👥 Anggota Kelompok

| Nama | NIM |
|---|---|
| _mochammad dzikri abbas_ | _103012500052_ |
| _Fauzan Yusuf Habibie_ | _103012500302_ |

**Mata kuliah:** Struktur Data
**Kampus:** Telkom University
