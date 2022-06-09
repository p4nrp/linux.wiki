Buat file baru proxy.conf.

    sudo nano /etc/apt/apt.conf.d/proxy.conf

ADD

 Acquire {
  HTTP::proxy "http://192.168.43.1:7071/";
  HTTPS::proxy "http://192.168.43.1:7071/";
 }


ATAU 

   sudo gedit /etc/apt/apt.conf

ADD 

 Acquire::http::proxy "http://10.4.2.1:8089/";
 Acquire::https::proxy "https://10.4.2.1:8089/";






