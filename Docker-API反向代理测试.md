### 测试环境
```
CentOS 7.0，docker 1.12
API version 1.23（ 如Get https://127.0.0.1:2375/v1.23/containers/json）
```
### 将docker改为远程访问
修改配置文件：(ubuntu是vi /etc/default/docker)
```
service docker stop
vi /usr/lib/systemd/system/docker.service
(ubuntu16: vi /lib/systemd/system/docker.service)
```  
确保一下内容加入这个文件。这个设置为了让linux在重启后自动执行服务。  
```
[Service]
ExecStart=/usr/bin/dockerd -H tcp://10.0.7.105:2375 -H fd://
```  
然后执行  
```
systemctl daemon-reload
service docker start
```  
换一台机器，执行  
```
docker -H tcp://10.0.7.105:2375 ps
```  
（执行结果略）
从结果可以看到docker ps访问的7.105机器上的docker环境，而不是本机的。
如果执行以下命令会看到报错：  
```
docker --tls=true -H tcp://10.0.7.105:2375 ps
An error occurred trying to connect: Get https://10.10.56.2:2375/v1.23/containers/json: http: server gave HTTP response to HTTPS client
```
从以上报错可以知道docker的命令行实际上是通过json格式的Rest API访问的远程机器上的docker守护进程。 
### 设置nginx以便反向代理2375端口
关于nginx的下载和安装可以参考[这里](https://github.com/wbwangk/wbwangk.github.io/blob/master/_posts/2016-08-01-Nginx%E5%AE%89%E8%A3%85echo%E6%8F%92%E4%BB%B6.md)。
Docker API走的TCP协议而不是http协议。而nginx默认安装的模块不会代理TCP协议。需要额外安装stream模块。所以要执行：
```
./configure --prefix=/opt/nginx --with-stream
```
之后的make命令也要执行。
然后在nginx配置文件中增加如下内容（与http{}区块并列）：
```
stream {
        server {
                listen 2375;
                proxy_pass 10.10.56.2:2375;
        }
}
http {
    ......
}
```
重新加载nginx，在nginx所在机器上执行：
```
docker -H localhost:2375 ps
```
会发现执行结果是56.2这台机器上的，而不是本地的。
### 用TLS保护Docker API网络连接
需要建立一个CA来产生证书，参考[这里](https://docs.docker.com/engine/security/https/)。
如果用NGINX来建立TLS连接，则需要部署stream_ssl_module模块。则安装nginx使用一下命令：
```
./configure --prefix=/opt/nginx --with-stream --with-stream_ssl_module
```
但实测没有调试通过，不知道原因。
