Tujuan :  
![WhatsApp Image 2021-07-19 at 15 59 35](https://user-images.githubusercontent.com/43722553/126574008-9f3f8e43-d08c-4bfa-9e4c-c3139f3c2b19.jpeg)

IP PC    : 192.168.88.26  
IP PLC   : 192.168.88.100  
IP Raspi : 192.168.88.101  

Langkah pengerjaan :  
A. Di PC Windows :  
1. Buka CMD / Powershell dengan "Run as Administrator"
2. Lihat daftar interface dengan command
```
netsh interface show interface
```
dan akan menampilkan,  
![image](https://user-images.githubusercontent.com/43722553/126574222-efc56395-8fbc-47f0-8c51-815d4b14fa69.png).  
3. Ubah rute packet yg menuju PLC menjadi ke Raspberry Pi
```
route add 192.168.88.0 mask 255.255.255.0 192.168.88.101 if 2
```
dan akan menampilkan,  
![image](https://user-images.githubusercontent.com/43722553/126575000-73e78586-9f63-453d-abb9-3e3302ac5e8d.png)  

B. Di Raspberry Pi
1. Enable the IP forwarding on Ubuntu
```
echo 1 > /proc/sys/net/ipv4/ip_forward
```
2. Add the following rules
```
iptables -t nat -A PREROUTING -i eth0 -p tcp -m tcp -j DNAT --to-destination 192.168.88.100
iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 192.168.88.26
```

Source:  
- https://superuser.com/questions/437747/ip-routing-forwarding
- https://serverfault.com/questions/326493/basic-iptables-nat-port-forwarding