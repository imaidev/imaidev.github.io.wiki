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
curl -H "Authorization:Basic d2J3YW5nOjEyMzQ1NmE/" https://xxxxxxx
```
cURL还支持--user(简写-u)参数来简化base64计算过程，如：
```
curl -u "wbwang:123456a?" https://xxxxxxx
```
上述两种curl调用方式效果是一样的。

## http基础认证密码文件
apache http server内置一个htpasswd工具来生成密码文件。使用密码文件而不是直接在服务器上存明文是为了防止密码泄漏。
htpasswd的安装之ubuntu：
```
$ apt-get install apache2-utils
```
htpasswd的安装之centos：
```
$ yum install httpd-tools
```
使用htpasswd生成密码文件：
```
$ htpasswd -nb wbwang 123456a?
wbwang:$apr1$KhCOgv2q$sT7h7YL8tmyE.HSNquk/y/
```
或
```
$ htpasswd -cb t.tt wbwang 123456a?
```
这样就生成了一个密码文件，名字是t.tt
如果想用java程序实现密码文件的生成，参考[Java实现htpasswd密钥生成器](Java实现htpasswd密钥生成器)。

## 使用nginx实现http基础认证
nginx的相关配置文件如下：
```
        server {
                listen 443;
                server_name couchdb.imaicloud.com;
                auth_basic "Auth";
                auth_basic_user_file vhosts/t.tt;
               ....   
        }
```
vhosts位于nginx的配置文件目录下。
在这种配置下，如果用浏览器访问```https://couchdb.imaicloud.com```，浏览器会弹出一个窗口要求输入用户名口令。如果t.tt中包含了签名生成的密码文件，则在窗口中输入wbwang和123456a?然后提交就可以通过认证。输错了密码则会提示401错误。

## http基础认证的用途1：API Key认证
在[IAM测试](IAM测试)文章中有API Key如何生成的描述。其基本原理是：
IAM对ApiKey id和ApiKey secret使用htpasswd算法进行MD5散列，类似：
```
$ htpasswd -cb t.tt $IAM_APIKEY_ID $IAM_APIKEY_SECRET
```
在IAM的实现中，IAM_APIKEY_ID和IAM_APIKEY_SECRET是两个随机数。
NGINX的配置见上一章。
API Key的使用方式在[IAM测试](IAM测试)也有描述，即：
```
$ export IAM_APIKEY_ID=xxxx IAM_APIKEY_SECRET=xxxxx
$ curl -i -u $IAM_APIKEY_ID:$IAM_APIKEY_SECRET \
"https://dev.imaicloud.com/iam/api/v1/tenant/current"
```
API调用往往是应用发起，为了保密应使用https。如果不知道应用如何发起https调用参考：[Java HttpClient无证书访问HTTPS请求](Java HttpClient无证书访问HTTPS请求)。

## http基础认证的用途2：docker镜像库认证
docker官方文档中有利用nginx进行docker镜像库基础认证的[说明](https://docs.docker.com/registry/recipes/nginx/)
其中nginx的配置文件节选：
```
  server {
    listen 443 ssl;
    server_name registry.imaicloud.com;
    location /v2/ {
      # To add basic authentication to v2 use auth_basic setting.
      auth_basic "Registry realm";
      auth_basic_user_file /etc/nginx/conf.d/nginx.htpasswd;
     ....
```
上面的nginx.htpasswd将从IAM中导出。
实现了docker镜像库基础认证后，必须登录才能push镜像到镜像库，具体的命令行如下：
```
docker login -u=wbwang -p=123456a? registry.imaicloud.com
docker tag ubuntu registry.imaicloud.com/test
docker push registry.imaicloud.com/test
docker pull registry.imaicloud.com/test
```