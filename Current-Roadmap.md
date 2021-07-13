# Current Roadmap

## Step 1
- Pengenalan wireshark
- Percobaan penggunaan wireshark beserta analisisnya
## Step 2 
- Pengenalan PLC dan instalasi Codesys dan Festo Field Device Tools
- Percobaan menjalankan source code di PLC
## Step 3
- Percobaan membaca paket data dari codesys ke PLC
- Analisis paket data dari codesys ke PLC
## Step 4
- Percobaan menangkap paket data yg berisi tanda pengenal PLC, sehingga perangkat PLC dapat dikenal oleh Festo Field Device Tools
  - mengenali "percakapan" antara Festo Field dengan PLC ketika scan menggunakan proxy
  - menjadikan raspberry (atau semacamnya) biar dikenali sebagai PLC oleh Festo Field ketika scan
## Step 5
- Percobaan mengekstrak file hasil compile codesys
  - mengenali "compiled file" hasil download Codesys menggunakan proxy
  - mengekstrak "compiled file" dari Codesys dengan bantuan proxy
## Step 6
- Percobaan mengupload "compiled file" dari raspberry (atau semacamnya) menuju PLC