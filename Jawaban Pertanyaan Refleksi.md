Jawaban Pertanyaan Refleksi

1. Mengapa fungsi power() dipanggil di dalam term()?

Karena operator pangkat (^) punya prioritas lebih tinggi dibandingkan perkalian (\*) dan pembagian (/).

Jadi saat parsing, operasi pangkat harus diproses lebih dulu supaya hasil perhitungannya sesuai aturan matematika.

Contohnya:

a ^ 2 \* b

akan dihitung menjadi:

(a ^ 2) \* b

Kalau 'power()' tidak dipanggil di dalam `term()`, urutan operasinya bisa salah.

2. Apa yang terjadi jika variabel z tidak ada di symbol_table?

Kalau variabel 'z' tidak ada di 'symbol_table', maka compiler akan menampilkan semantic error karena variabel tersebut belum dikenali.

Contoh error:

python
Semantic Error: Undefined variable 'z'

Hal ini dilakukan supaya program tidak memakai variabel yang belum didefinisikan.

3. Mengapa instruksi a ^ 2 harus muncul lebih dahulu pada TAC?

Karena TAC mengikuti urutan proses pada AST (Abstract Syntax Tree).

Pada ekspresi:

a ^ 2 + b \* c

compiler akan menghitung operasi yang prioritasnya lebih tinggi terlebih dahulu, yaitu a ^ 2.

Setelah itu baru menghitung b \* c, lalu hasil keduanya dijumlahkan.

Jadi TAC yang muncul:
t1 = a ^ 2
t2 = b \* c
t3 = t1 + t2

Urutan tersebut menunjukkan bahwa operasi pangkat diproses lebih dulu sebelum penjumlahan.
