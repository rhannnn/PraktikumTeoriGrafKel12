# Praktikum Teori Graf — Kelompok 12

Repositori ini berisi dua program praktikum Teori Graf yang ditulis dalam Jupyter Notebook:

1. **`knights_tour.ipynb`** — mencari rupa-rupa jalur kuda (*Knight's Tour*) pada papan catur dengan algoritma heuristik Warnsdorff + backtracking + pengulangan acak.
2. **`lis_tree.ipynb`** — mencari *Largest Increasing Subsequence* (LIS) dari sebuah deret bilangan dengan pendekatan struktur *tree*.

---

## Daftar Isi

- [Struktur Direktori](#struktur-direktori)
- [Persyaratan](#persyaratan)
- [Alur Penggunaan Program](#alur-penggunaan-program)
  - [Alur Knight's Tour](#alur-knights-tour)
  - [Alur LIS dengan Tree](#alur-lis-dengan-tree)
- [Cara Penggunaan](#cara-penggunaan)
- [Input](#input)
- [Output](#output)
- [Contoh](#contoh)

---

## Struktur Direktori

```
.
├── knights_tour.ipynb   # Program Knight's Tour (Warnsdorff + backtracking)
├── lis_tree.ipynb       # Program LIS berbasis tree
└── README.md            # Dokumentasi ini
```

---

## Persyaratan

- Python 3.x
- Jupyter Notebook / JupyterLab (atau VS Code dengan ekstensi Jupyter)
- Library pendukung:
  - `random` (bawaan Python)
  - `matplotlib` (untuk menggambar papan Knight's Tour)

Instalasi dependency:

```bash
pip install notebook matplotlib
```

---

## Alur Penggunaan Program

### Alur Knight's Tour

```
Mulai
  │
  ▼
Tentukan parameter: ukuran papan (n), posisi awal (col, row),
mode ("open" / "closed"), dan seed (opsional)
  │
  ▼
Validasi: jika mode "closed" dan n ganjil → tampilkan pesan, selesai
  │
  ▼
Buat RNG (random.Random(seed)) dan mulai percobaan (attempt = 1..2000)
  │
  ▼
[solve] Inisialisasi papan visited, path = [start], counter = 0
  │
  ▼
[backtrack]
  ├─ Jika path sudah mengunjungi n*n kotak →
  │     cek syarat closed (kotak akhir menyerang kotak awal)
  │     ├─ Ya → kembalikan path (solusi ditemukan)
  │     └─ Tidak → lanjut backtrack
  ├─ Jika counter > node_limit (200000) → hentikan percobaan ini
  └─ Selain itu:
        ├─ Ambil tetangga valid & belum dikunjungi (neighbors)
        ├─ Acak urutannya (rng.shuffle)
        ├─ Urutkan berdasarkan degree terkecil (heuristik Warnsdorff)
        └─ Coba setiap kandidat secara rekursif (backtracking)
  │
  ▼
Solusi ditemukan? ── Tidak ──► percobaan berikutnya dengan urutan acak baru
  │ Ya
  ▼
Cetak info (mode, papan, awal, jumlah percobaan)
  │
  ▼
Cetak papan nomor langkah (print_board)
  │
  ▼
Gambar rute (draw): titik hijau = awal, kotak merah = akhir,
garis putus-putus merah = langkah penutup (closed)
  │
  ▼
Selesai
```

Ringkasnya: **input parameter → validasi → pencarian dengan Warnsdorff + backtracking → percobaan ulang acak jika gagal → cetak papan → visualisasi grafik**.

### Alur LIS dengan Tree

```
Mulai
  │
  ▼
Masukkan deret bilangan (dipisahkan spasi atau koma)
  │
  ▼
[build_tree] Bangun tree:
  ├─ Buat root (value = None, index = -1)
  └─ Untuk setiap elemen setelah node saat ini yang nilainya lebih besar,
        buat child dan rekursif (expand)
  │
  ▼
[count_nodes] Hitung jumlah vertex tree (termasuk root)
  │
  ▼
[print_tree] Tampilkan struktur tree (opsional, show_tree=True)
  │
  ▼
[longest_paths] Telusuri semua path dari root, ambil path terpanjang
  │
  ▼
Tampilkan: panjang LIS dan semua LIS yang mungkin
  │
  ▼
Selesai
```

Ringkasnya: **input deret → bangun tree → hitung vertex → tampilkan tree → cari path terpanjang → cetak panjang & semua LIS**.

---

## Cara Penggunaan

### 1. Menjalankan notebook

```bash
# Kloning repositori
git clone https://github.com/rhannnn/PraktikumTeoriGrafKel12.git
cd PraktikumTeoriGrafKel12

# Jalankan Jupyter
jupyter notebook
```

Buka file notebook yang diinginkan melalui antarmuka Jupyter, lalu jalankan sel secara berurutan (**Run All** atau `Shift + Enter` per sel).

### 2. Menggunakan `knights_tour.ipynb`

- Jalankan sel_definisi fungsi terlebih dahulu (sel 1–7).
- Untuk contoh *Open Tour*, jalankan sel:

  ```python
  tour_open = run(n=8, col=0, row=0, mode="open", seed=1)
  ```

- Untuk contoh *Closed Tour*, jalankan sel:

  ```python
  tour_closed = run(n=8, col=0, row=0, mode="closed", seed=1)
  ```

- Untuk mencoba posisi awal lain, ubah parameter `col`, `row`, atau `mode`, lalu jalankan kembali sel terakhir:

  ```python
  tour_custom = run(n=8, col=3, row=4, mode="closed")
  ```

### 3. Menggunakan `lis_tree.ipynb`

- Jalankan sel definisi fungsi (sel 1–4) secara berurutan.
- Untuk contoh dari slide, jalankan:

  ```python
  seq = [4, 1, 13, 7, 0, 2, 8, 11, 3]
  hasil = solve(seq)
  ```

- Untuk input sendiri, jalankan sel terakhir:

  ```python
  raw = input("Masukkan deret bilangan (pisahkan dengan spasi/koma): ")
  seq_user = [int(x) for x in raw.replace(",", " ").split()]
  if seq_user:
      solve(seq_user, show_tree=False)
  else:
      print("Input kosong")
  ```

  Gunakan `show_tree=True` jika ingin menampilkan visualisasi tree-nya.

---

## Input

### Knight's Tour

Fungsi utama `run(n, col, row, mode, seed)` menerima parameter:

| Parameter | Tipe | Default | Keterangan |
|-----------|------|---------|------------|
| `n` | int | `8` | Ukuran papan catur (n × n) |
| `col` | int | `0` | Kolom posisi awal (0-based, 0 s.d. n-1) |
| `row` | int | `0` | Baris posisi awal (0-based, 0 s.d. n-1) |
| `mode` | str | `"open"` | `"open"` atau `"closed"` |
| `seed` | int/None | `None` | Seed RNG agar hasil dapat direproduksi |

> Catatan: `closed tour` tidak mungkin untuk papan berukuran ganjil (`n % 2 == 1`).

### LIS dengan Tree

- Berupa **deret bilangan bulat** yang dimasukkan melalui `input()`.
- Pemisah yang diterima: **spasi** dan/atau **koma**.
- Contoh: `9 6 5 8 2 3 4 3` atau `9, 6, 5, 8, 2, 3, 4, 3`.
- Input kosong akan menghasilkan pesan `Input kosong`.
- Fungsi `solve(seq, show_tree=True)` menerima:
  - `seq` — list bilangan bulat
  - `show_tree` — jika `True`, tampilkan struktur tree; jika `False`, sembunyikan.

---

## Output

### Knight's Tour

1. **Info ringkas** di konsol, misalnya:

   ```
   Mode: open tour | Papan: 8x8 | Awal: (0, 0) | Percobaan: 1
   ```

2. **Papan nomor langkah** — matriks n × n berisi nomor urutan kunjungan kuda (mulai dari 1 di posisi awal). Contoh potongan:

   ```
     1  34   3  36  31  38  21  24
     4  35  32  25  20  23  30  39
     ...
   ```

3. **Informasi tambahan (khusus closed tour)**:

   ```
   Langkah terakhir menyerang kotak awal: True
   ```

4. **Visualisasi grafik** (matplotlib):
   - Garis hitam = rute perjalanan kuda
   - Titik hijau = kotak awal (dengan panah arah langkah pertama)
   - Kotak merah = kotak akhir
   - Garis putus-putus merah = langkah penutup pada *closed tour*
   - Sumbu x diberi label huruf `a..h`, sumbu y diberi label angka `1..8`

5. Pesan khusus: `Closed tour tidak mungkin pada papan berukuran ganjil.` atau `Solusi tidak ditemukan.`

### LIS dengan Tree

1. Deret yang diproses dan jumlah vertex tree:

   ```
   Deret: [4, 1, 13, 7, 0, 2, 8, 11, 3]
   Jumlah vertex tree (termasuk root): 49
   ```

2. (Opsional) Struktur tree dalam notasi `├──` / `└──` saat `show_tree=True`.

3. Panjang LIS dan semua subsequence terpanjang:

   ```
   Panjang LIS: 4
   Semua LIS:
      [4, 7, 8, 11]
      [1, 7, 8, 11]
      [1, 2, 8, 11]
      [0, 2, 8, 11]
   ```

---

## Contoh

### Contoh 1 — Knight's Tour (Open, 8×8)

```python
tour_open = run(n=8, col=0, row=0, mode="open", seed=1)
```

### Contoh 2 — Closed Tour dari posisi lain

```python
tour_custom = run(n=8, col=3, row=4, mode="closed")
```

### Contoh 3 — LIS dari slide

```python
seq = [4, 1, 13, 7, 0, 2, 8, 11, 3]
hasil = solve(seq)   # Panjang LIS: 4
```

### Contoh 4 — LIS dengan input pengguna

```
Masukkan deret bilangan (pisahkan dengan spasi/koma): 9 6 5 8 2 3 4 3
Deret: [9, 6, 5, 8, 2, 3, 4, 3]
Jumlah vertex tree (termasuk root): 16

Panjang LIS: 3
Semua LIS:
   [2, 3, 4]
```

---

## Kelompok 12

Dibuat untuk tugas praktikum Teori Graf.
