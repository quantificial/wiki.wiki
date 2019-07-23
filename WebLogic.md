## Quick Start

start from docker

create domain.properties with the following information
```
username=weblogic
password=weblogic1
```

execute
```
$ docker run -d -p 7001:7001 -p 9002:9002 \
      -v $PWD:/u01/oracle/properties store/oracle/weblogic:12.2.1.3
```


## Resources
