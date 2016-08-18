postfix的安装和SMTP原理参考[使用postfix搭建邮件发送服务器](使用postfix搭建邮件发送服务器)

## 邮件发送REST服务
发送的邮件暂不支持附件、抄送、回复。  
```
URI: https://dev.imaicloud.com/mail/outbox  
method: post  
Content-Type: application/json  
```
下面是请求json串的参数，都不能空：  
from：发送邮箱地址
htmlbody：邮件正文
subject：邮件主题
to：收件人邮箱地址。logstash的email插件文档说支持逗号隔开的多个收件人地址，但实测不行，原因不明。

例子：
```
$ curl -H 'Content-Type: application/json' -XPOST 'https://dev.imaicloud.com/mail/outbox' -d '{ "from": "webb@imailcloud.com",  "htmlbody": "this is a test body.",  "subject": "test by webb", "to": "javacup00@163.com" }'

注意：本服务发送的邮件启用了imaicloud.com域的DKIM签名。

## 实现原理

NGINX的配置：
```
server {
        listen 443;
        server_name  dev.imaicloud.com;
        location /mail/outbox {
              proxy_pass http://10.0.7.107:8080;
        }
}
```
10.0.7.107上的logstash之http插件监听8080端口。  
lostash的配置：
```
input {
        http {  port => 8080
                codec => "json"  }
}
filter{
    json{  source => "message" }
}
output {
        email { address => "10.0.9.105"
                to => "%{to}"
                from => "%{from}"
                subject => "%{subject}"
                htmlbody => "%{htmlbody}"   }
}
```
postfix安装在了10.0.9.105机器上，默认SMTP端口是25。
如果不配置上述的json filter，则http请求json串当成message的值，如：
```
{ "message": "....rest请求json串...."}
```
增加了上述filter后，message对象的值被提出后放置在整个json串的根目录上。