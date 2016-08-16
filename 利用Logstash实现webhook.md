[参考了logstash官方文档](https://www.elastic.co/guide/en/logstash/current/getting-started-with-logstash.html)：

### 安装Logstash
验证环境位于10.0.7.107
```
# rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch
```
在```/etc/yum.repos.d/```目录下增加了一个```logstash.repo```文件，放入以下内容：
```
[logstash-2.3]
name=Logstash repository for 2.3.x packages
baseurl=https://packages.elastic.co/logstash/2.3/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
然后用yum安装：```# yum install logstash```
执行```# whereis logstash```，发现安装目录是/opt/logstash。
### 启动Logstash
```
$ cd /opt/logstash
$ bin/logstash -f conf/logstash.conf --auto-reload --reload-interval 2 
```
logstash的启动较慢，从logstash2.3开始支持配置文件的自动加载。最后的2表示每隔2秒检测一下配置文件的变化。
### 测试github插件和github webhook
```
$ bin/logstash-plugin install logstash-input-github
```
配置文件conf/logstash.conf:
```
input {
        github {
                port => 3003
        }
}
output {
        exec {
                command => "echo %{[commits][0][message]}"
        }
        stdout { }
}
```
Nginx的相关配置：
```
     server {
                listen 443;
                server_name dockerui.imaicloud.com;
                location /webb/ {
                        proxy_pass http://10.0.7.107:3003;
```
以上配置省去了ssl相关部分。上述配置使dockerui.imaicloud.com/webb/反向代理到了logstash github插件的3003端口。

在github的某库上定义一个webhook：```https://dockerui.imaicloud.com/webb/  (all events)```。这会导致任何对于该库修改都会在logstash上产生一个事件(如修改README.md)。
github的webhook的请求体是一个json对象，部分节选：
```
{
    "commits": [
        {
             ....
            "message": "Update README.md",
             ....
        }]
}
```
根据配置文件```command => "echo %{[commits][0][message]}"```，会通过echo命令输出内容：```Update README.md```

如果把echo命令改成```docker build https://github.com/imaidev/pyjojo-utils.git```，则任何对于库imaidev/pyjojo-utils的修改都会触发该库的docker镜像的重新构建（需要在库的根目录下定义Dockerfile文件）。

这也是hub.docker.com（或阿里云doker镜像库）实现github自动构建的原理。真正要实用化,必然涉及构建事件的合并,设定构建的时间间隔,毕竟构建一次比较费时。