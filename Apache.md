## Quick Start

Install XAMMP in windows

### Reverse Proxy

Enable Modules
```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

Create Virtual Host
```
<VirtualHost *:80>
ServerName aaa.davidou.org
ProxyRequests off
<Proxy *>
Order allow,deny
Allow from all
</Proxy>

ProxyPass / http://192.168.0.100/
ProxyPassReverse / http://192.168.0.100/
ProxyPreserveHost on
</VirtualHost>
```


## Resources

REVERSE PROXY 反向代理設定

http://blog.davidou.org/archives/1334