Buat file baru proxy.conf.

    sudo nano /etc/apt/apt.conf.d/proxy.conf

ADD

 Acquire {
  HTTP::proxy "http://192.168.43.1:7071/";
  HTTPS::proxy "http://192.168.43.1:7071/";
 }



