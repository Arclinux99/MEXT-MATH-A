# Penjelasan Probabilitas Kembali ke Titik Asal setelah 4 Lemparan Dadu

### Tujuan
Kita ingin menghitung probabilitas bahwa titik \( P \) akan kembali ke titik asal setelah 4 lemparan dadu, berdasarkan aturan gerakan berikut:
- **Angka 6**: P kembali ke titik asal (O).
- **Angka 1, 2, 3**: P bergerak ke arah positif.
- **Angka 4, 5**: P bergerak ke arah negatif.

### Langkah 1: Persamaan Dasar
Kita ingin menghitung jumlah cara yang memungkinkan P kembali ke titik asal setelah 4 lemparan. Persamaan dasar yang kita gunakan adalah:

\[
2x + z = 4
\]
di mana:
- **\( x \)** adalah jumlah langkah positif (berasal dari angka 1, 2, atau 3).
- **\( y \)** adalah jumlah langkah negatif (berasal dari angka 4 atau 5).
- **\( z \)** adalah jumlah angka 6 yang dilempar (yang tidak mempengaruhi pergerakan karena mengembalikan P ke titik asal).

### Langkah 2: Menyelesaikan Persamaan
Dari persamaan \( x = y \) (karena total pergerakan harus sama untuk langkah positif dan negatif), kita dapat menyelesaikan untuk beberapa nilai \( x \) dan \( z \).

1. **Jika \( x = 0 \)**:
   \[
   2(0) + z = 4 \quad \Rightarrow \quad z = 4
   \]
   Jadi, ada 4 angka 6 dan tidak ada pergerakan positif atau negatif.

2. **Jika \( x = 1 \)**:
   \[
   2(1) + z = 4 \quad \Rightarrow \quad z = 2
   \]
   Jadi, ada 1 langkah positif, 1 langkah negatif, dan 2 angka 6.

3. **Jika \( x = 2 \)**:
   \[
   2(2) + z = 4 \quad \Rightarrow \quad z = 0
   \]
   Jadi, ada 2 langkah positif dan 2 langkah negatif, dan tidak ada angka 6.

### Langkah 3: Menghitung Jumlah Kombinasi
Sekarang, kita perlu menghitung jumlah cara untuk mendapatkan kombinasi pergerakan ini.

#### Kasus 1: \( x = 0 \), \( z = 4 \)
- **Kondisi**: Semua lemparan dadu menunjukkan angka 6, tidak ada pergerakan.
- **Jumlah cara**: Hanya ada **1 cara** untuk ini (semua lemparan adalah angka 6).

#### Kasus 2: \( x = 1 \), \( z = 2 \)
- **Kondisi**: 1 langkah positif, 1 langkah negatif, dan 2 angka 6.
- Kita menghitung cara mengatur 2 angka 6 di dalam 4 lemparan dadu:
  \[
  \binom{4}{2} = 6
  \]
- Kemudian, memilih 1 posisi untuk langkah positif dari 2 sisa posisi:
  \[
  \binom{2}{1} = 2
  \]
- Terakhir, memilih 1 posisi untuk langkah negatif dari sisa posisi:
  \[
  \binom{1}{1} = 1
  \]
- **Jumlah cara**: \( 6 \times 2 \times 1 = 12 \) cara.

#### Kasus 3: \( x = 2 \), \( z = 0 \)
- **Kondisi**: 2 langkah positif dan 2 langkah negatif, tidak ada angka 6.
- Kita menghitung cara mengatur 2 langkah positif dan 2 langkah negatif di dalam 4 lemparan dadu:
  \[
  \binom{4}{2} = 6
  \]
- **Jumlah cara**: **6 cara**.

### Langkah 4: Total Kombinasi
Sekarang kita jumlahkan semua kemungkinan kombinasi:

\[
1 (\text{dari } x = 0, z = 4) + 12 (\text{dari } x = 1, z = 2) + 6 (\text{dari } x = 2, z = 0) = 19
\]

### Langkah 5: Menghitung Probabilitas
Dengan total kemungkinan hasil lemparan dadu \( 6^4 = 1296 \), maka probabilitas untuk kembali ke titik asal adalah:

\[
\text{Probabilitas} = \frac{19}{1296} \quad \approx \quad \frac{7}{18}
\]

### Diagram Alur (Flowchart)
Untuk memudahkan pemahaman, berikut adalah diagram alur (flowchart) yang menggambarkan proses ini:

![Diagram Alur](flowchart.png)

### Kesimpulan
Dengan mengikuti langkah-langkah ini, kita dapat menghitung probabilitas bahwa titik P akan kembali ke titik asal setelah 4 lemparan dadu, yaitu **7/18**.

