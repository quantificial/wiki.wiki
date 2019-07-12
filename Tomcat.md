## Quick Start

configurate the users

```
tomcat-user.xml

<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<role rolename="manager-jmx"/>
<role rolename="manager-status"/>
<user username="admin" password="111111" roles="manager-gui,manager-script,manager-jmx,manager-status"/>
```


## Resources

Tomcat8配置tomcat-users.xml配置

https://blog.csdn.net/JeamKing/article/details/77826318

What is Tomcat default administrator password ?

https://www.mkyong.com/tomcat/tomcat-default-administrator-password/