# Studi Kasus 3: Outdated & Vulnerable Dependencies

## Permasalahan

Dependensi aplikasi yang menggunakan versi lama berpotensi memiliki celah keamanan. Oleh karena itu, diperlukan pemeriksaan dan pembaruan dependensi secara berkala.

## Analisis

Pemeriksaan dilakukan menggunakan perintah `npm audit` untuk mengetahui kerentanan pada dependensi. Versi Express yang digunakan sebelumnya adalah 4.18.2.

## Solusi

Beberapa langkah penanganan yang dilakukan:

1. Menjalankan `npm audit` untuk memeriksa kerentanan.
2. Menjalankan `npm audit fix` untuk memperbaiki kerentanan yang dapat ditangani secara otomatis.
3. Memperbarui Express ke versi 4.22.3 menggunakan `npm install express@4.22.3 --save-exact`.
4. Memeriksa kembali dependensi menggunakan `npm audit`.
5. Membangun ulang Docker image dan menjalankan kembali container Service A.

## Hasil

- Express berhasil diperbarui dari versi 4.18.2 menjadi 4.22.3.
- `npm audit` menunjukkan 0 vulnerabilities.
- Pemeriksaan sintaks menggunakan `node --check index.js` berhasil.
- Docker image Service A berhasil dibangun ulang.
- Container `service-a-container` berhasil dijalankan pada port 3000.
- Versi Express di dalam container telah diperbarui.