## Quick Start

consul agent -server -bootstrap-expect 1 -data-dir consul-data -node n1 -u1

consul agent -server -bootstrap-expect 1 -data-dir consul-data -node=n1 -datacenter=dc1 -ui -bind=127.0.0.1

consul members

try register services and perform query
```
curl -X PUT -d '{"Datacenter": "sz-1", "Node": "mysql-1", "Address": \
"mysql-1.node.consul","Service": {"Service": "mysql", "tags": ["master","v1"], \
"Port": 3306}}' http://127.0.0.1:8500/v1/catalog/register

curl -X PUT -d '{"Datacenter": "sz-1", "Node": "mysql-2", "Address": \
"mysql-2.node.consul","Service": {"Service": "mysql", "tags": ["slave","v1"],\
"Port": 3306}}' http://127.0.0.1:8500/v1/catalog/register

curl http://127.0.0.1:8500/v1/catalog/service/mysql
```

use consul join to form the cluster

consul join [ip address]

## Resources

spring cloud: 使用consul来替换eureka

https://www.cnblogs.com/yjmyzz/p/replace-eureka-with-consul.html

Eureka 2.X停止开发，注册中心Consul使用详解

https://zhuanlan.zhihu.com/p/40176945

Spring Cloud Eureka Consul使用和对比

https://blog.csdn.net/ZYC88888/article/details/81453647

使用consul实现分布式服务注册和发现

https://tonybai.com/2015/07/06/implement-distributed-services-registery-and-discovery-by-consul/

使用Consul做服务发现的若干姿势

https://cloud.tencent.com/developer/article/1368802


