介绍几个有代表性的logstash插件。[数据来源](https://www.elastic.co/guide/en/logstash/current/input-plugins.html)

## input插件
#### http  
响应http请求，把请求打包成事件。可以作为webhook的实现。  
#### http-poller  
按一定时间间隔对某地址发出http请求，把响应打包成事件。可以作为定时器实现，也可作为“检测”实现。
#### exec
按一定时间间隔执行某个系统命令，把命令输出打包成事件。输出插件也有exec。
#### IMAP
定期扫描收件目录，把邮件转化成事件，然后删除邮件。输出插件中有email。
#### JDBC
间隔性执行SQL，将关系数据库中的变化了的数据转化事件。每条记录生成一个事件。可以保存最后处理的数据位置。
#### log4j
监听log4j的socket端口，将log4j日志转化为事件。
#### rabbitmq
从rabbitmq中读取消息，转化为事件。输出插件中也有rebbitmq。
#### redis
从redis的list、channel或pattern_channel中读取数据，打包为事件。logstash官方推荐redis作为队列和缓存。输出插件中也有redis。
#### stdin
从标准输入（命令行）中获取数据，打包为事件。每一行一个事件。输出插件中有stdout。
#### websocket
通过websocket协议读取事件。目前仅实现了客户端模式，即作为websocket客户端期望从服务器读取消息。输出插件中也有websocket。

## Output插件
output插件用于logstash输出事件，或与其他进程对接。
#### email
将事件转化为邮件发送出去。需要SMTP服务器。
#### elasticsearch
将事件保存到elasticsearch。这是ELK栈的组织部分。之后可以检索，或进一步输出到kibana。
#### exec
根据事件执行某系统命令。
#### file
将事件以各种格式保存到文件。
#### http
把事件转化为对某个URL的调用。不支持codec。支持并行调用。
#### mongodb
将事件写入mongodb。
#### rabbitmq
将事件写入rabbitmq的队列。输入插件也有rabbitmq。
#### redis
将事件写入redis队列。输入插件也有redis。
#### stdout
将事件写入操作系统的标准输出（屏幕）。
#### websocket
这个插件充当websocket服务器，将事件广播到任何连上来的客户端。

## Filter插件
Filter插件在事件处理流程中，运行在input和output插件的中间，一般执行条件操作。
#### aggregate
将几个事件组合成一个事件。
#### clone
克隆出新事件。
#### geoip
将ip转化为地理坐标。
#### grok
常用插件之一。将非结构化数据转化为字段(field)。
#### json
？？
#### multiline
将多行日志转化成一个事件。默认是一行一个事件。
#### sleep
睡眠指定时间，会导致logstash挂起指定时间。一般用于控制日志的处理速度。
#### xml
将xml数据解析为字段(field)