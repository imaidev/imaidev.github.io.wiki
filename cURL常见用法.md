[参考](https://curl.haxx.se/docs/manual.html)

cURL是一个常用的linux命令行工具，它可以模仿浏览器发送各种HTTP请求。  
最简单的用法：```$ curl http://127.0.0.1:80```或```$ curl http://qq.com```  
#### HTTP命令(-X)
```$ curl -X DELETE http://某域名.com/某资源id ``` 表示删除某个资源
#### HTTP表单数据(-d)
```
$ curl -X POST http://某域名.com -d 'field1=value1&field2=value2'
```
```
$ curl -X POST http://127.0.0.1:5984/demo \
            -d '{"company": "Example, Inc."}'
```
上例是向couchdb的demo数据库中添加文档的例子。

#### HTTP头(-H)
```
$ curl -H 'Content-Type: application/json' \
            -X POST http://127.0.0.1:5984/demo \
            -d '{"company": "Example, Inc."}'
```
在http头中指定了POST数据是json格式的。

#### 操作cookie(-c -b)
```
$ curl -c cookiec.txt  http://www.linux.com
```
从服务器返回的cookie数据被保存到了cookiec.txt文件中。

```
$ curl -b cookiec.txt http://www.linux.com
```
把cookiec.txt文件中数据当cookie发给服务器。-c和-b参数相结合就模拟了浏览器的cookie功能。

直接在命令行上模拟cookie的写法：
```
 curl -vX PUT http://127.0.0.1:5984/mydatabase \
       --cookie AuthSession=YW5uYTo1Nzg2MzU4RTqigPm9-aUOs2Q7qaBZcTRvvOUCHg 
```
#### 上传文件
以上传couchdb的附件为例演示curl上传文件的功能:
```
curl -vX PUT http://127.0.0.1:5984/albums/6e1295ed6c29495e54cc05947f18c8af/artwork.jpg?rev=2-2739352689 \
     --data-binary @artwork.jpg -H "Content-Type:image/jpg"
```

#### json格式化显示
安装 jq
```
apt-get install jq
```
使用jq格式化显示json
```
cat tt.json | jq .
```
如果curl输出是json，则：
```
curl xxxxx   | jq .
```