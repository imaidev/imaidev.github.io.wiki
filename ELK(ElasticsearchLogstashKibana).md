### 容器方式启动Elasticsearch
[参考](https://hub.docker.com/_/elasticsearch/)
```
docker run -d -v "$PWD/esdata":/usr/share/elasticsearch/data  \
 -v "$PWD/config":/usr/share/elasticsearch/config \
-p 9200:9200 -p 9300:9300 -Des.node.name="TestNode" -name elasticsearch elasticsearch
```