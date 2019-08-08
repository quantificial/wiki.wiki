## Quick Start

Basic Tutorial

http://linux.vbird.org/linux_basic/

run java application and get the pid...

```shell
nohup java -Xms2048m -Xmx8g -XX:+UseG1GC -XX:MetaspaceSize=1g -XX:MaxMetaspaceSize=3g -Dfile.encoding=UTF-8 -Doracle.jdbc.autoCommitSpecCompliant=false -jar application.jar arg1 arg2 > app.log 2>&1 &
echo $! > app.pid
```

kill process

```shell
kill -9 `cat app.pid`
```

## Resources

upgrade Linux Mint to 19

https://www.tecmint.com/upgrade-to-linux-mint-19/