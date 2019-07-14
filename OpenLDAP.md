## Quick Start

**Vagrant LDAP VM**

https://github.com/fivetanley/vagrant-ldap-vm

**LDAP Query**

```
ldapsearch -x uid=test1 -b dc=localhost -H ldap://192.168.1.188
ldapsearch -xLLL uid=test1 -b dc=localhost -H ldap://192.168.1.188 dn uid gecos memberOf gidNumber homeDirectory loginShell
```

**Lightweight LDAP Browser**

https://www.ldapadministrator.com/download.htm

**Use LDAP admin to change password**

```
ldappasswd -H ldap://ipaddress -x -D "uid=root,cn=users,dc=localhost" -W -S "uid=test2,cn=users,dc=localhost"
```

**Change LDAP user password by providing the previous password**

```
ldappasswd -H ldap://ipadderss -x -D "uid=test2,cn=users,dc=localhost" -W -S "uid=test2,cn=users,dc=localhost"
```

**List the groups in which the user belongs to**

```
ldapsearch -h ipaddress -x -b "dc=localhost" "(&(cn=*)(memberUid=test2))" dn
``` 

## Resources

### LDAP Administration

我花了一个五一终于搞懂了OpenLDAP

https://segmentfault.com/a/1190000014683418

Apache Directory

https://directory.apache.org/studio/download/download-windows.html

使用Ubuntu Server架設LDAP伺服器

https://magiclen.org/ubuntu-server-ldap/

Using LDAP on Synology

https://blogging.dragon.org.uk/using-ldap-on-synology/

Synology tutorial

https://www.synology.com/zh-tw/knowledgebase/DSM/help/DirectoryServer/ldap_server

How To Change Account Passwords on an OpenLDAP Server

https://www.digitalocean.com/community/tutorials/how-to-change-account-passwords-on-an-openldap-server

### Spring Boot

Spring Boot中使用LDAP来统一管理用户信息

http://blog.didispace.com/spring-boot-ldap-user/

LDAP Authentication with Spring Boot

https://medium.com/@lejinkr/ldap-authentication-with-spring-boot-7b2d3fd08277

Password Encoder

https://dzone.com/articles/password-encoder-migration-with-spring-security-5

Guide to Spring Data LDAP

https://www.baeldung.com/spring-data-ldap

OpenLDAP使用疑惑解答及使用Java完成LDAP身份认证

https://www.cnblogs.com/lanxuezaipiao/p/3664676.html