根据docker service label中定义的域名将请求路由到docker swarm模式的服务。这是[项目地址](https://github.com/tpbowden/swarm-ingress-router)。
### 概述
swarm ingress router应用由三个服务构成：  
 - redis，缓存label中定义的域名和相关元数据
 - collector，收集docker元数据，如相关label，把数据放入redis
 - route server，将http请求路由到对应的服务中

swarm ingress router应用用到两个docker镜像：  
 - redis:3.2-alpine
 - tpbowden/swarm-ingress-router，其中包含了collector和route server

测试时使用nginx镜像，充当路由的目标服务。
### 前提环境
swarm-ingress-router只能运行在docker swarm模式集群中，需要docker引擎版本大于1.12。docker swarm模式集群的搭建参考文档[docker swarm模式测试](https://github.com/imaidev/imaidev.github.io/wiki/docker-swarm%E6%A8%A1%E5%BC%8F%E6%B5%8B%E8%AF%95)。  
下面的所有命令均运行在docker swarm模式集群的主节点上。
### 创建overlay网络
需要创建两个overlay网络：  
 - router-management，用于连接swarm-ingress-router的三个服务（redis、collector和route server）
 - frontends，用于连接route server和多个充当路由目标的服务(本次测试的nginx)

创建overlay网络的命令：
```
docker network create --driver=overlay frontends
docker network create --driver=overlay router-management
```
### 创建swarm-ingress-router的三个服务
**创建redis存储服务**
```
docker service create --name router-storage --network router-management redis:3.2-alpine
```
注意redis存储服务使用的overlay网络是router-management。

**创建collector服务**
```
docker service create --name router-backend --constraint node.role==manager --mount \
  target=/var/run/docker.sock,source=/var/run/docker.sock,type=bind --network router-management \
  tpbowden/swarm-ingress-router:latest -r router-storage:6379 collector
```
使用--constraint参数指定collector服务只能运行在集群的主节点上。使用--mount参数定义docker.sock文件映射，用于collector访问docker api获取docker元数据，如label。collector服务使用的overlay网络也是router-management。-r参数定义了redis存储服务的名称和端口号。

**创建路由server服务**
```
docker service create --name router --mode global -p 80:8080 -p 443:8443 --network frontends \
  --network router-management tpbowden/swarm-ingress-router:latest -r \
  router-storage:6379 server -b 0.0.0.0
```
路由server服务同时加入了两个overlay网络，frontends和router-management。--mode global参数指出创建的是个全局服务，即每个节点上都要创建任务。

三个swarm-ingress-router服务都创建后，可以查看服务清单：
```
$ docker service ls
ID            NAME            MODE        REPLICAS  IMAGE
627l3t30dia2  router          global      3/3       tpbowden/swarm-ingress-router:latest
m7273dyoskq4  router-backend  replicated  1/1       tpbowden/swarm-ingress-router:latest
r1kzsf8654ar  router-storage  replicated  1/1       redis:3.2-alpine
```
###启动测试应用
```
docker service create --name frontend --label ingress=true --label ingress.dnsname=example.local \
  --label ingress.targetport=80 --network frontends nginx
```
被测试的服务要加入的overlay网络是frontends。要使路由功能起作用，swarm服务必须定义以下三个label：
 - ```ingress=true```
 - ```ingress.dnsname=<your service's external DNS name>```
 - ```ingress.targetport=<your service's externally-facing port>```

nginx的对外服务端口是80，如果换成redis，则应是：```ingress.targetport=6379```。  
