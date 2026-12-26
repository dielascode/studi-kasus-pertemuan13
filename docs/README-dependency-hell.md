
# Dokumentasi Dependency Hell

## 1. Pengertian

Dependency Hell merupakan kondisi ketika suatu aplikasi atau beberapa service menggunakan versi dependency yang berbeda sehingga berpotensi menimbulkan konflik kompatibilitas.

## 2. Studi Kasus

Pada praktikum ini terdapat dua service yang menggunakan framework Express dengan versi berbeda.

| Service | Dependency | Versi |
|---|---|---|
| Service A | Express | 4.18.2 |
| Service B | Express | 5.0.0 |

## 3. Implementasi

Setiap service dijalankan menggunakan Docker Container secara terpisah.

- Service A berjalan pada port 3000.
- Service B berjalan pada port 3001.

## 4. Hasil Pengujian

Kedua service berhasil dijalankan secara bersamaan tanpa konflik dependency.

- Service A: http://localhost:3000
- Service B: http://localhost:3001

## 5. Kesimpulan

Penggunaan Docker membantu mengisolasi lingkungan setiap service sehingga masing-masing dapat menggunakan versi dependency yang berbeda tanpa mengganggu service lainnya.
