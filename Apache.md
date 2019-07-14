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
ServerName test1.local
ProxyRequests off
<Proxy *>
Order allow,deny
Allow from all
</Proxy>

ProxyPass /test http://192.168.0.8/test
ProxyPassReverse /test http://192.168.0.8/test
ProxyPreserveHost on
</VirtualHost>
```


## Resources

REVERSE PROXY 反向代理設定

http://blog.davidou.org/archives/1334