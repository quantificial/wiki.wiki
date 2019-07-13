## Quick Start

LDAP Query

```
ldapsearch -x uid=test1 -b dc=localhost -H ldap://192.168.1.188
ldapsearch -xLLL uid=test1 -b dc=localhost -H ldap://192.168.1.188 dn uid gecos memberOf gidNumber homeDirectory loginShell


```

Lightweight LDAP Browser
https://www.ldapadministrator.com/download.htm

## Resources

Using LDAP on Synology

https://blogging.dragon.org.uk/using-ldap-on-synology/

synology tutorial

https://www.synology.com/zh-tw/knowledgebase/DSM/help/DirectoryServer/ldap_server