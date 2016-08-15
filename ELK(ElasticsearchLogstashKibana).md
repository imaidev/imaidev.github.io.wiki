参考：http://kibana.logstash.es/content/（饶琛琳）
### 启动Elasticsearch
[参考](https://hub.docker.com/_/elasticsearch/)，验证环境位于10.0.7.107
```
docker pull registry.cn-hangzhou.aliyuncs.com/imaidev/elasticsearch
docker tag registry.cn-hangzhou.aliyuncs.com/imaidev/elasticsearch elasticsearch
docker run -d -v /opt/v-es/data:/usr/share/elasticsearch/data  \
-p 9200:9200 -p 9300:9300 --name elasticsearch elasticsearch
```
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