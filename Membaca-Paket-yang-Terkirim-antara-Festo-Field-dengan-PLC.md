Selanjutnya, mencoba "membaca" paket yang terkirim antara Festo Field dengan PLC.
1. Buat clone repository pada https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC.
* "git clone https://github.com/Magang-TRI-UGM-2019-STECHOQ/MITM-PLC" di dalam cmd /git bash (lokasi cmd ada di folder desktop)
2. Buka file "scan.pcapng". Pilih frame dengan port 990.
3. Buka file proxyUDP.py dengan cmd.
4. Gunakan perintah python proxyUDP.py . Maka akan tertampil susunan perintah untuk meremote pesan broadcast seperti berikut : localport:remoteaddr:remoteport
5. Python proxyUDP.py 990:192.168.88.100:990. Tekan enter.
6. Scan Festo Field.
7. Akan tertampil paket yang berisi pesan "WhereAreYou.01" sebagai pesan A.
   ![Pesan A](https://user-images.githubusercontent.com/87190027/125564731-134d2a06-bae3-46c6-acf7-729d669bebc2.jpeg)
8. Nantinya akan tertampil balasan Pesan B "WhereAreYou.02000EF05F47E3 192.168.088.100 255.255.255.000 CPX-E-CEC-M1 FESTO CPX CPX-E-CEC-M1 1.0.6-cbafae5f7.20191001 ARMv7 dari PLC ke PC.
   ![WhatsApp Image 2021-07-12 at 16 48 10](https://user-images.githubusercontent.com/87190027/125564780-7742bc89-3d69-473a-9240-879765655136.jpeg)
9. Karena port 990 pada ip tersebut masih terbuka, maka broadcast tidak akan terhenti dan menjadi sebuah pesan looping.* 