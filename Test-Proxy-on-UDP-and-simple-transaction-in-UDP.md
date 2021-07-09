Memang benar kita bisa menangkap, membaca dan menganalisis semua paket data yg dikirimkan dari PC ke PLC menggunakan wireshark.

Tetapi untuk memasuki langkah selanjutnya, kita perlu mengubah apa yg kita amati selama ini ke dalam bentuk program sendiri.

Untuk pengetesan proxy bisa mencoba :  
1. Jalankan python proxyUDP.py 9999:127.0.0.1:9998
2. Jalankan python receiver.py
3. Jalankan python sender.py