#一、开发环境验证
##服务器列表
```
logstash服务器 + Kafka消费端: 10.0.0.8.107  
Kafka zookeepepr节点：10.0.14.202,10.0.14.203,10.0.14.204
Kafka broker节点：10.0.14.205、206、207
```
##logstash配置
/opt/logstash/conf/udp.conf
```
input{
    udp{
        port=>9999 #监听本地9999端口，用于接收udp数据
    }
}
output{
    kafka{
        topic_id => "wifi_sniffer"  #用于wifi消息的topic
        bootstrap_servers => "10.0.14.205:6667,10.0.14.206:6667,10.0.14.207:6667" #kafka broker列表
    }
}
```
启动logstash：
```
cd /opt/logstash/
./bin/logstash -f conf/udp.conf
```
##kafka消费端启动
事先在该服务器安装kafka客户端，仅用于kafka消费验证<br>
编辑/etc/hosts，添加zookeeper三个节点的域名映射：
```
10.0.14.205 idap-agent-205.idap.com
10.0.14.206 idap-agent-206.idap.com
10.0.14.207 idap-agent-207.idap.com
```
进入kafka安装目录：
```
./bin/kafka-console-consumer.sh --zookeeper 10.0.14.202:2181,10.0.14.203:2181,10.0.14.204:2181 --from-beginning --topic wifi_sniffer
```
##模拟udp请求
```
echo "48cd02#F4:8C:50:0A:B9:87|FF:FF:FF:FF:FF:FF|00|04|5|-80#Mar 1, 2017 8:34:59 AM" > /dev/udp/10.0.8.107/9999
```
kafa消费端控制台输出：
```
{"message":"48cd02#F4:8C:50:0A:B9:87|FF:FF:FF:FF:FF:FF|00|04|5|-80#Mar 1, 2017 8:34:59 AM\n","@version":"1","@timestamp":"2017-03-07T11:03:14.957Z","host":"10.10.11.194"}
```
message内容既是原始udp数据

#二、logstash+kafka安装部署手册
##安装logstash、kafka
[logstash-2.3.4](https://download.elastic.co/logstash/logstash/logstash-2.4.1.tar.gz)<br>
[kafka](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.8.2.0/kafka_2.10-0.8.2.0.tgz)<br>
```
wget https://download.elastic.co/logstash/logstash/logstash-2.4.1.tar.gz
wget https://www.apache.org/dyn/closer.cgi?path=/kafka/0.8.2.0/kafka_2.10-0.8.2.0.tgz
```
下载完成后，解压：
```
tar -xf logstash-2.4.1.tar.gz
tar -xf kafka_2.10-0.8.2.0.tgz
```
##修改Kafka配置
进入Kafka解压目录：
```
cd kafka_2.10-0.8.2.0
```
###修改config/zookeeper.properties:
```
clientPort=2181
```
默认端口2181
###修改config/server.properties:
```
port=9092 #socket listener port
host.name=localhost #远程连接时，要设置成实际IP
advertised.host.name=localhost #远程连接时，要设置成实际IP
advertised.port=9092 #broker port
zookeeper.connect=localhost:2181 #zookeeper列表，多个以逗号分隔
```
###创建名为“wifi_sniffer”的topic
```
./bin/kafka-topics.sh --zookeeper localhost:2181 --create --topic wifi_sniffer --replication-factor 1 --partitions 1
```
##配置Logstash
进入Logstash解压目录
```
cd logstash-2.3.4
mkkdir conf
cd conf
vi udp.conf
```
编辑 udp.conf配置文件:
```
input{
    udp{
        port=>9999 #监听本机的9999端口，接收udp信息
    }
}
output{
    stdout{
        codec=>rubydebug
    }
    kafka{
        topic_id => "wifi_sniffer" # topic name
        bootstrap_servers => "localhost:9092" #Kafka broker ip+port，可以设置多个，以逗号分隔
    }
}
```
##启动Kafka、Logstash
启动Kafka：
```
./bin/zookeeper-server-start.sh ../config/zookeeper.properties &
./bin/kafka-server-start.sh ../config/server.properties &
```
启动Kafka消费,用来接收Kafka传递的消息：
```
./bin/kafka-console-consumer.sh --zookeeper localhost:2181 --from-beginning --topic wifi_sniffer
```
启动Logstash
```
./bin/logstash -f conf/udp.conf
```
