### 容器方式启动Elasticsearch
[参考](https://hub.docker.com/_/elasticsearch/)，验证环境位于10.0.7.107
```
docker pull registry.cn-hangzhou.aliyuncs.com/imaidev/elasticsearch
docker run -d -v /opt/v-es/data:/usr/share/elasticsearch/data  \
-p 9200:9200 -p 9300:9300 registry.cn-hangzhou.aliyuncs.com/imaidev/elasticsearch
```