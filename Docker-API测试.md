### 测试环境
```
CentOS 7.0，docker 1.12
API version 1.23（ 如Get https://127.0.0.1:2375/v1.23/containers/json）
```
### 将docker改为远程访问
修改配置文件：  
```
service docker stop
vi /usr/lib/systemd/system/docker.service
```  
确保一下内容加入这个文件。这个设置为了让linux在重启后自动执行服务。  
```
[Service]
ExecStart=/usr/bin/dockerd -H tcp://10.0.7.105:2375
```  
然后执行  
```
service docker start
```  
检查设置结果用：  
```
ps aux | grep docker | grep -v grep
```  
换一台机器，执行  
```
docker -H tcp://10.0.7.105:2375 ps
```  
从结果可以看出docker ps访问的7.105机器上的docker环境，而不是本机的。
如果执行以下命令会看到报错：  
```
docker --tls=true -H tcp://10.0.7.105:2375 ps
An error occurred trying to connect: Get https://10.10.56.2:2375/v1.23/containers/json: http: server gave HTTP response to HTTPS client
```
从以上报错可以知道docker的命令行实际上是通过json格式的Rest API访问的远程机器上的docker守护进程。 


