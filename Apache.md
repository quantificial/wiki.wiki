## Quick Start

Install XAMMP in windows for apache testing

https://www.apachefriends.org/index.html

Windows Host File

`C:\WINDOWS\system32\drivers\etc\hosts`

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
	ProxyVia Off
	ProxyPreserveHost On
	AllowEncodedSlashes NoDecode

	<Proxy *>
		Order allow,deny
		Allow from all
	</Proxy>

ProxyPass /demo/ http://127.0.0.1:8080/demo/ nocanon
ProxyPassReverse /demo/ http://127.0.0.1:8080/demo/

#ProxyPass / http://127.0.0.1:8080/demo/
#ProxyPassReverse / http://myserverurl.org:8080/myapplication/

</VirtualHost>
```

### Enable SSL


## Resources

REVERSE PROXY 反向代理設定

http://blog.davidou.org/archives/1334

Using Jetty with an Apache Proxy

https://help.percussion.com/rhythmyx/implementation/jetty/using-jetty-with-an-apache-proxy.html

Apache as Reverse Proxy with SSL

https://ubuntuforums.org/showthread.php?t=2064909

在Apache上設定安裝SSL憑證(XAMPP)

https://blog.hahasmile.com/%E5%9C%A8apache%E4%B8%8A%E8%A8%AD%E5%AE%9A%E5%AE%89%E8%A3%9Dssl%E6%86%91%E8%AD%89/
