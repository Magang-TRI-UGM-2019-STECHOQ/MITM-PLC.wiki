# MITM PLC

## Abstrak
- PLC adalah perangkat elektronik serupa dengan arduino yg berguna untuk mengolah sensor dan aktuator. PLC memiliki daya tahan lebih tinggi secara fisik dibandingkan oleh arduino, hal inilah yg menyebabkan PLC lebih banyak digunakan di bidang industrial (industrial grade).
- PLC yg akan digunakan adalah Festo CPX E CEC C1 / Festo CPX E CEC M1
- PLC Festo menggunakan IDE/Compiler Codesys
- Untuk bahasa yg digunakan di Codesys adalah Structured Text yg termasuk ke dalam IEC 61131-3
- Tool lain yg diperlukan adalah Festo Field Device Tool, yg berguna untuk mengenali semua perangkat PLC Festo yg berada pada jaringan yg sama.
- PLC Festo hanya bisa dihubungkan ke perangkat lain menggunakan kabel LAN

## Tujuan
- Mengekstrak file hasil compile-an dari codesys
- Mengetahui bagaimana festo field bisa mengenali suatu perangkat dari PLC
- Mengetahui bagaimana mengunggah compiled file ke PLC tanpa Codesys

## Daftar Isi
- [Target yg diinginkan](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Main-Project)
- [Langkah-langkah yg dikerjakan](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Current-Roadmap)
- [Tutorial penggunaan Codesys Festo](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Tutorial-Festo-CPX-E-CEC-C1)
- [Sampel Wireshark ketika download dan scan](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Capture-packets-on-download-and-scan)
- [Tutorial mengekstrak file dari wireshark](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Extract-file-from-Wireshark)
- [Pengetesan proxy UDP dan transaksi sederhana melalui UDP](https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC/wiki/Test-Proxy-on-UDP-and-simple-transaction-in-UDP)