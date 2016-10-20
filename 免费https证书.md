letsencrypt.org可以发放免费的https证书。。

### nginx的配置
如果要为```service.imaicloud.com、imaicloud.com和www.imaicloud.com```申请https证书，则nginx首先要配置：
```
server {
    listen 80;
    server_name service.imaicloud.com imaicloud.com www.imaicloud.com;
    root /opt/nginx/html-imaicloud/;
    location ~ /.well-known/acme-challenge/ {
        allow all;
    }
}
```
### 安装代理

需要在web server上安装一个代理，letsencrypt官方推荐[cetbot](https://certbot.eff.org/)。这里用nginx作为web server。
```
$ sudo yum install epel-release
$ sudo yum install certbot
```
### 方式一：通过界面
执行cetbot：
```$ sudo certbot certonly```
会弹出一个简陋的导航窗口。选择```webroot```，然后输入下列域名：
```
imaicloud.com,www.imaicloud.com,dockerui.imaicloud.com,dev.imaicloud.com,ethercalc.imaicloud.com,etcd.imaicloud.com, couchdb.imaicloud.com,uba.imaicloud.com,registry.imaicloud.com,mail.imaicloud.com
```
之后输入nginx的web root目录（如``/opt/nginx/html-imaicloud```）。屏幕会提示英文的“恭喜”，以及产生的证书目录：
```
/etc/letsencrypt/live/imaicloud.com/fullchain.pem
```
### 方式二：通过命令行
```
$ sudo certbot certonly --webroot -w /opt/nginx/html-imaicloud/ -d imaicloud.com -d www.imaicloud.com -d dockerui.imaicloud.com -d dev.imaicloud.com -d ethercalc.imaicloud.com -d etcd.imaicloud.com -d couchdb.imaicloud.com -d uba.imaicloud.com -d registry.imaicloud.com -d mail.imaicloud.com -d service.imaicloud.com
```
系统会弹出一个窗口让你确认。
### certbot干了什么
certbot会在web server的webroot目录下创建隐藏的目录和文件。如nginx如果安装在/opt目录下，root指定为html，则cetbot会在```/opt/nginx/html```目录下创建```/.well-known/acme-challenge```的网页。let's encrypt的官网会调用这个网页 ，目的是查看certbot所在的webserver是否对于要发放证书的域名有控制权。

ertbot还会在```/etc/letsencrypt/live/```目录下创建目录存放数字证书。如：

```
/etc/letsencrypt/live/imaicloud.com/fullchain.pem
/etc/letsencrypt/live/imaicloud.com/privkey.pem
```

### nginx的https相关配置
之前配置的80端口，现在配置443端口，nginx的配置文件：

```
server {
    listen       443;
    server_name  imaicloud.com;
    root   html;
    ssl                  on;
    ssl_certificate      /etc/letsencrypt/live/imaicloud.com/fullchain.pem;
    ssl_certificate_key  /etc/letsencrypt/live/imaicloud.com/privkey.pem;
```
nginx重新装载配置文件。然后就可以用浏览器访问```https://imaicloud.com```来测试了。
### 自动续订(renew)
letsencrypt的证书的有效期是90天。如果想续订，执行：
```
$ sudo certbot renew --dry-run
```
也可以用定时器执行：
```
$ sudo certbot renew --quiet 
```
letsencrypt官方建议每天执行以上代码两次。如果证书未到期，则以上代码将什么也不做。

### letsencrypt证书的使用限制
每个域名每周可以申请20个证书。每个证书最多包含100个子域名。即每周最多为2000个子域名申请证书。证书的内容（指域名、ip等）不变的情况下重新申请称为renew，每周最多可以renew5次。  
letsencrypt的证书有效期为3个月。等距离到期不到1个月时可以续订(renew)。

### 另外：OpenSSL介绍
Mozialla的trust store：https://hg.mozilla.org/mozilla-central/raw-file/tip/security/nss/lib/ckfw/builtins/certdata.txt（专属格式）
CURL有一个PEM格式的镜像库：http://curl.haxx.se/docs/caextract.html

Most users turn to OpenSSL because they wish to configure and run a web server that supports SSL. That process consists of three steps: (1) generate a strong private key, (2) create a Certificate Signing Request (CSR) and send it to a CA, and (3) install the CA-provided certificate in your web server.

Creating a new CA involves several steps: configuration, creation of a directory structure and initialization of the key files, and finally generation of the root key and certificate. This section describes the process as well as the common CA operations.