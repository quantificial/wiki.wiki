## Quick Start

edit the config file

run nginx to start the application

run nginx -t to check the syntax

run nginx -s reload to reload the configuration

```
# basic setup

server{
    listen 80;
    server_name example.yourdomain.com;
    location / {
    
        proxy_pass http://www.your-real-domain.com;
 
        proxy_set_header X-Real-IP $remote_addr;
        
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;

        proxy_max_temp_file_size 0;
    }
}
```
## Resources

Setting hash ip and pass client ip through the loading balance to down stream

https://serverfault.com/questions/832790/sticky-sessions-with-nginx-proxy

Hot reload configuration

https://serverfault.com/questions/378581/nginx-config-reload-without-downtime

service nginx reload or /etc/init.d/nginx reload
