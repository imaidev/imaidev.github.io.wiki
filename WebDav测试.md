### 安装nginx
在ubuntu16(xenial)上测试。使用apt-get安装nginx，需要首先设置nginx安装源（xenial是ubuntu16的版本号）。安装nginx后用命令查看nginx的几个关键安装路径([参考nginx官方安装导引](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/))。
```
# wget http://nginx.org/keys/nginx_signing.key
# apt-key add nginx_signing.key
# echo 'deb http://nginx.org/packages/ubuntu/ xenial nginx' >> /etc/apt/sources.list
# echo 'deb-src http://nginx.org/packages/ubuntu/ xenial nginx' >> /etc/apt/sources.list
# apt-get update
# apt-get install nginx -y
# whereis nginx
nginx: /usr/sbin/nginx /usr/lib/nginx /etc/nginx /usr/share/nginx /usr/share/man/man8/nginx.8.gz
```
nginx配置文件位于/etc/nginx目录；网页位于/usr/share/nginx目录。需要注意的是，如果没有设置apt源为nginx.org（应使用的ubuntu源），则安装后nginx配置文件内容可能与本文略有不同。  
### 配置nginx启用WebDav支持
按说nginx安装后默认加载ngx_http_dav_module模块的，需要增加--with-http_dav_module参数后重新编译的。但实测安装后自动启用了WebDav模块，所以直接修改配置文件即可。
在/etc/nginx/nginx.conf中添加下面内容（也可在/etc/nginx/conf.d/default.conf中添加）：
```
    location / {
        root   html-webdav;
        index  index.html index.htm;
        #开启文件列表功能
        autoindex on;

## webdav by webb
    client_body_temp_path /var/nginx/temp;
    dav_methods PUT DELETE MKCOL COPY MOVE;
    create_full_put_path  on;
    dav_access    group:rw  all:r;
    }
```
需要自己建/var/nginx/temp这个目录，或设置为已存在的目录。NGINX支持的WebDav协议并不完整，仅支持PUT DELETE MKCOL COPY MOVE这些http方法，但很多情况下够用了。
修改配置文件后需要重新加载：
```
$ nginx -t
$ nginx -s reload
```
有时nginx重新加载时提示PID被锁住，需要执行service nginx restart重启nginx进程。  
### 简单测试WebDav
```
$ curl localhost
(屏幕会显示/usr/share/nginx/html/index.html中内容)
$ cp /usr/share/nginx/html/index.html  /usr/share/nginx/html/index2.html
(将首页复制一份，以便测试。如果愿意可以修改一下index2.html的内容)
$ curl localhost/index2.html
(显示新建的index2.thml的内容)
$ curl -X DELETE localhost/index2.html
$ curl localhost/index2.html
(这时显示404错误，表明index2.html已经被上一个curl命令删除了)
```
到这时就表明WebDav已经启用成功了。因为一般的http协议是不能删除网页的。  
如果nginx提示```403 Forbidden```说明nginx进程对于```html-webdav```目录没有写权限。增加写权限的命令：
```
$ chmod 777 html-webdav
```
html-webdav目录的权限应为drwxrwxrwx。设定之前的权限是drwxr-xr-x。

### 其他WebDav方法测试  

### 文件移动(文件改名)  
```
$ curl -X MOVE --header 'Destination:http://localhost/index2.html' 'http://localhost/index.html'
$ curl localhost/index2.html
可以看到index2.html又有了。实测MOVE方法的返回值是204，可能与nginx的webdav模块的实现有关。
```
####创建目录  

```
$ curl -X MKCOL 'http://localhost/webdav/'
(webdav后面的斜线必须要)
```
####上传文件

```
$ curl -T '/etc/hosts' 'http://localhost/'
$ curl localhost/hosts
(可以看到hosts文件的内容)
```
由于开启了nginx的文件列表功能，也可以直接在浏览器上查看http://localhost/或http://localhost/webdav/。最后的斜线要有。

### imaicloud对于WebDav的支持
webdav.imaicloud.com已开启WebDav支持。如使用下面的命令测试创建目录：
```
$ curl -X MKCOL 'http://webdav.imaicloud.com/webb/'
```
实际测试中碰到了CORS跨域问题。因为原来设置CORS时没有考虑到MKCOL、DELETE等WebDav方法。修改了nginx配置文件，如：
```
 if ($request_method = 'OPTIONS') {
     add_header 'Access-Control-Allow-Origin' '*';
     add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS,DELETE, PUT, COPY, MOVE,MKCOL';
```

### AJAX测试
创建了一个html网页，利用ajax测试webdav功能：
```
<html>
<head>
<script type="text/javascript">
function loadXMLDoc() {
  var xmlhttp;
  xmlhttp=new XMLHttpRequest();
  xmlhttp.onreadystatechange=function() {
  if (xmlhttp.readyState==4 && xmlhttp.status==200) {
    document.getElementById("myDiv").innerHTML=xmlhttp.responseText;
    }
  }
  xmlhttp.open("MKCOL","http://localhost/webb/",true);
  xmlhttp.send();
}
</script>
</head>
<body>

<h2>AJAX</h2>
<button type="button" onclick="loadXMLDoc()">请求数据</button>
<div id="myDiv"></div>

</body>
</html>

```
除了MKCOL外，上述网页还可以测试DELETE方法。
下面一段代码是使用jquery的MOVE方法：
```
	var moveBtn = document.getElementById("moveBtn");
	moveBtn.onclick = function(){
	    $.ajax({
	    	beforeSend: function(req){
    		req.setRequestHeader('Destination',"http://192.168.1.141/index2.html");
	    	url: "http://192.168.1.141/index.html",              //请求地址
	        type: "MOVE",                       //请求方式
	        success: function (response, xml) {
	            // 此处放成功后执行的代码     },
	        fail: function (status) {
	            // 此处放失败后执行的代码    }
		})
	}
```
除了本地部署nginx+webdav模块外，还可以直接使用http://webdav.imaicloud.com进行测试。如：
```
$ curl -T '/etc/hosts' http://webdav.imaicloud.com/
```

