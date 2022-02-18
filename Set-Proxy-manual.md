Buat file baru proxy.conf.

    sudo nano /etc/apt/apt.conf.d/proxy.conf

ADD

 Acquire {
  HTTP::proxy "http://127.0.0.1:8080";
  HTTPS::proxy "http://127.0.0.1:8080";
 }



