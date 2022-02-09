# Fetch SSl-cert, cooperation with IT (locked document)
- https://docs.google.com/document/d/1fIC4apg8S1mXeJ5zRpBdmcODYX5-KqMAhwvzGcT77kg/edit  

# Inspiration from 
- https://ssl-config.mozilla.org/#server=nginx&version=1.17.7&config=intermediate&openssl=1.1.1k&guideline=5.6
- Replace `default_server;` with the name of your server - i.e `birdrecoveries.nrm.se`
- Replace `ssl_certificate /path/to/signed_cert_plus_intermediates;`
- And replace  `ssl_certificate_key /path/to/private_key;`

# Inspiration from 
- https://github.com/Naturhistoriska/tumlare-laravel-docker/blob/main/nginx-proxy/tumlare-ssl.conf 