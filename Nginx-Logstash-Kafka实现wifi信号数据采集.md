#一、安装logstash、kafka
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
#二、修改Kafka配置
进入Kafka解压目录：
```
cd kafka_2.10-0.8.2.0
```
##修改config/zookeeper.properties:
```
clientPort=2181
```
默认端口2181
##修改config/server.properties:
```
port=9092 #socket listener port
host.name=localhost #远程连接时，要设置成实际IP
advertised.host.name=localhost #远程连接时，要设置成实际IP
advertised.port=9092 #broker port
zookeeper.connect=localhost:2181 #zookeeper列表，多个以逗号分隔
```
##创建名为“wifi_sniffer”的topic
```
./bin/kafka-topics.sh --zookeeper localhost:2181 --create --topic wifi_sniffer --replication-factor 1 --partitions 1
```
#三、配置Logstash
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
#四、启动Kafka、Logstash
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
#五、验证
启动Kafka、Logstash后，就可以向虚拟机的9999端口发送UDP请求，logstash监听到9999端口的udp请求后，logstash作为kafka的producer角色，通过kafka输出插件，转发到kafka，此时kafka的wifi_sniffer消费端，就可以接收到该消息；<br>
模拟发送udp请求：
```
echo "48cd02#F4:8C:50:0A:B9:87|FF:FF:FF:FF:FF:FF|00|04|5|-80#Mar 1, 2017 8:34:59 AM" > /dev/udp/localhost/9999
```
logstash接收到的数据：
```
{
       "message" => "48cd02#F4:8C:50:0A:B9:87|FF:FF:FF:FF:FF:FF|00|04|5|-80#Mar 1, 2017 8:34:59 AM\n",
      "@version" => "1",
    "@timestamp" => "2017-03-07T08:38:46.470Z",
          "host" => "127.0.0.1"
}
```
Kafka wifi_sniffer消费端接收到的数据：
```
{"message":"48cd02#F4:8C:50:0A:B9:87|FF:FF:FF:FF:FF:FF|00|04|5|-80#Mar 1, 2017 8:34:59 AM\n","@version":"1","@timestamp":"2017-03-07T08:27:11.011Z","host":"127.0.0.1"}
```
#六、nginx代理
生产环境可通过nginx反向代理，处理udp（nginx需要添加）请求：
```
stream{
        upstream udps{
                server 127.0.0.1:9999;
        }
        server {
                listen 53 udp;
                proxy_pass udps;
        }
}
```
由nginx监听外网开放的53udp端口，转发请求到9999内网端口实现