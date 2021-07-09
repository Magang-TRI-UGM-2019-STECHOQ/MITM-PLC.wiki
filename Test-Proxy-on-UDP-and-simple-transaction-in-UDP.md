Memang benar kita bisa menangkap, membaca dan menganalisis semua paket data yg dikirimkan dari PC ke PLC menggunakan wireshark.

Tetapi untuk memasuki langkah selanjutnya, kita perlu mengubah apa yg kita amati selama ini ke dalam bentuk program sendiri.

Untuk pengetesan proxy bisa mencoba :  
1. Jalankan python proxyUDP.py 9999:127.0.0.1:9998
2. Jalankan python receiver.py
3. Jalankan python sender.py

![image](https://user-images.githubusercontent.com/43722553/125099787-97ece100-e102-11eb-8b4a-9b0326da0c2b.png)