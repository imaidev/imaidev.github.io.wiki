## http基础认证请求
客户端要发起http基础认证（Basic Authentication），需要在http头中增加一个Authentication域。这个域的计算分三步：
1. 用户名和口令与冒号隔开，即$user:$passwd，如"wbwang:123456a?"，其中```123456a?```是密码。
2. 对第一步的输出进行[Base64](https://en.wikipedia.org/wiki/Base64)编码。如"wbwang:123456a?"的BASE64编码是"d2J3YW5nOjEyMzQ1NmE/"
3. 在第2步输出的前面增加"Basic"和一个空格，如"Basic d2J3YW5nOjEyMzQ1NmE/"

要进行base64编码可以使用一些在线base64工具或linux命令行，如：
```
echo -n "wbwang:123456a?" | base64
```
使用cURL发起http基础认证请求：
```
curl -H "Authentication:Basic d2J3YW5nOjEyMzQ1NmE/" https://xxxxxxx
```
cURL还支持--user(简写-u)参数来简化base64计算过程，如：
```
curl -u "wbwang:123456a?" https://xxxxxxx
```
上述两种curl调用方式效果是一样的。

## http基础认证密码文件
apache http server内置一个htpasswd工具来生成密码文件。使用密码文件而不是直接在服务器上存明文是为了防止密码泄漏。