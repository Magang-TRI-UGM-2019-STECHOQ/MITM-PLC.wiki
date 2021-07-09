Istilah download berarti memindahkan file dari PC ke PLC, sedangkan upload adalah memindahkan file dari PLC ke PC

File yg akan kita ekstrak adalah file yg dikirimkan dari PC ke PLC

Lalu bagaimana cara ekstrak file dari pcapng ?
1. buka wireshark
2. file > open, pilih pcapng
3. cari baris awal/tengah/akhir paket dikirim
4. klik kanan pada baris lalu pilih follow > udp
5. muncul window baru, filter data yg tertampil sehingga hanya muncul data dari 192.168.88.26 (PC) ke 192.168.88.100 (PLC)
6. klik save as raw

Langkah2 untuk mengunduh dan mengupload packet bisa dilihat disini:  
https://help.codesys.com/api-content/2/codesys/3.5.12.0/en/_cds_loading_sourcecode_to_from_plc/