# Calibre-Web
Calibre-Web is a web app that offers a clean and intuitive interface for browsing, reading, and downloading eBooks using a valid Calibre database.
## Calibre-web - Note taking apps
[Official Calibre-Web Site](https://github.com/janeczku/calibre-web.git)

### Docker compose deployment 
```yaml
---
services:
  calibre-web:
    image: lscr.io/linuxserver/calibre-web:latest
    container_name: calibre-web
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Jakarta
      - DOCKER_MODS=linuxserver/mods:universal-calibre #optional
      - OAUTHLIB_RELAX_TOKEN_SCOPE=1 #optional
    volumes:
      - ./calibre-web/data:/config
      - ./calibre/library:/books
    ports:
      - 127.0.0.1:8083:8083
    restart: unless-stopped
```

### Nginx Vhost 
```nginx
---
upstream cbe-service {
        server 127.0.0.1:8083;
     }


server {
    server_name your.domain.sample;

    # Log files
    access_log /var/log/nginx/your.domain.sample.access.log;
    error_log /var/log/nginx/your.domain.sample.error.log warn;


    # Optional security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header X-XSS-Protection "1; mode=block";

    # Proxy everything to the internal NGINX service at 8443
    location / {
        client_max_body_size 256M; # Overrides server block for /uploads path
        proxy_pass http://cbe-service;  # Replace with actual internal IP
        proxy_ssl_verify off;  # Optional if using self-signed certs internally
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }

    listen 443 ssl; 
    ssl_certificate /etc/letsencrypt/live/your.domain.sample/fullchain.pem; 
    ssl_certificate_key /etc/letsencrypt/live/your.domain.sample/privkey.pem; 
    include /etc/letsencrypt/options-ssl-nginx.conf; 
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; 

}




server {
    if ($host = your.domain.sample) {
        return 301 https://$host$request_uri;
    } 


    server_name your.domain.sample;

    listen 80;
    return 404; 


}
```

### Download raw metadata.db to ./calibre-web/data for initial setup
```shell
cd ./calibre-web/data 
wget https://github.com/janeczku/calibre-web/raw/refs/heads/master/library/metadata.db
```

### Default login
Username: admin |
Password: admin123