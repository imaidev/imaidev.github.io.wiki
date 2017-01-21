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

上传文件使用了PUT方法，也可以用下列命令测试：
```
$ curl -X PUT 'http://localhost/' -d '<some content>'
```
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
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>	
		<style>
			.row {
				padding:10px;
			}
		</style>
	</head>
	<script type="text/javascript" src="https://code.jquery.com/jquery-1.12.4.min.js" ></script>
	<body>
		<div class="row">
			<label>创建test.json：</label> 
			<button id="putBtn" type="button">PUT</button>
		</div>
		<div class="row">
			<label>删除test.json：</label> 
			<button id="deletebtn" type="button">DELETE</button>
		</div>
		
		<div class="row">
			<label>测试HEAD方法：</label> 
			<button id="headBtn" type="button">HEAD</button>
		</div>
		
		<div class="row">
			<label>改名 test.json---testCopy.json：</label> <button id="moveBtn" type="button">MOVE</button>
		</div>
		
		<div class="row">
			<label>创建testmk目录：</label> 
			<button id="mkCol" type="button">MKCOL</button>
		</div>	
	</body>
	<script>
	
		/**
		 * PUT
		 */
		var putBtn = document.getElementById("putBtn");
		var putFilePath = "http://webdav.imaicloud.com/webdav/test.json";    //文件路径
		var fileContent = "{'msg':'Hello World!'}";   						//文件内容
		putBtn.onclick = function(){
			ajax({
		        url: putFilePath,              //请求地址
		        type: "PUT",                   //请求方式
		        data: fileContent,        	   //请求参数
		        success: function (response, xml) {
		            // 此处放成功后执行的代码
		        },
		        fail: function (status) {
		            // 此处放失败后执行的代码
		        }
		    });
		}
		
		/**
		 * 删除按钮
		 */
		var deleteBtn = document.getElementById("deletebtn");
		//删除文件路径
		var deleteFilePath = "http://webdav.imaicloud.com/webdav/test.json";
		deleteBtn.onclick = function(){
			var deleteFile = "";
			ajax({
		        url: deleteFilePath,              //请求地址
		        type: "DELETE",                   //请求方式
		        data: "",        			      //请求参数
		        success: function (response, xml) {
		            // 此处放成功后执行的代码
		        },
		        fail: function (status) {
		            // 此处放失败后执行的代码
		        }
		    });
		}
	/**
	 * HEAD
	 */
	var headBtn = document.getElementById("headBtn");
	var headFilePath = "http://webdav.imaicloud.com/webdav/test.json";
	headBtn.onclick = function(){
		ajax({
	        url: headFilePath,  //请求地址
	        type: "HEAD",                       			//请求方式
	        data: "",        								//请求参数
	        success: function (response, xml) {
	            // 此处放成功后执行的代码
	        },
	        fail: function (status) {
	            // 此处放失败后执行的代码
	        }
	    });
	}
	
	/**
	 * MOVE
	 */
	var moveBtn = document.getElementById("moveBtn");
	var reqPath = "http://webdav.imaicloud.com/webdav/test.json"; //请求路径
	var desPath = "http://webdav.imaicloud.com/webdav/testCopy.json"; //目标路径
	moveBtn.onclick = function(){
	    $.ajax({
	    	beforeSend: function(req){
	    		req.setRequestHeader('Destination',desPath);
			},
	    	url: reqPath,              			//请求地址
	        type: "MOVE",                       //请求方式
	            //请求参数
	        success: function (response, xml) {
	            // 此处放成功后执行的代码
	        },
	        fail: function (status) {
	            // 此处放失败后执行的代码
	        }
		})  
	}
	
	/**
	 * MKCOL
	 */
	var mkCol = document.getElementById("mkCol");
	var mkPath = "http://webdav.imaicloud.com/webdav/testmk/";
	mkCol.onclick = function(){
	    ajax({
	        url: mkPath,              //请求地址
	        type: "MKCOL",                       //请求方式
	        success: function (response, xml) {
	            // 此处放成功后执行的代码
	        },
	        fail: function (status) {
	            // 此处放失败后执行的代码
	        }
	    });  
	}
	
	/**
	 * 原声ajax方法
	 * @param {Object} options
	 */
    function ajax(options) {
        options = options || {};
        options.type = (options.type || "GET").toUpperCase();
        options.dataType = options.dataType || "json";
        var params = options.data;

        //创建 - 非IE6 - 第一步
        if (window.XMLHttpRequest) {
            var xhr = new XMLHttpRequest();
        } else { //IE6及其以下版本浏览器
            var xhr = new ActiveXObject('Microsoft.XMLHTTP');
        }

        //接收 - 第三步
        xhr.onreadystatechange = function () {
        	/**
        	 * 打印返回信息
        	 */
        	//console.log("xhr.readyState=="+xhr.readyState);
        	//console.log("xhr.responseText=="+xhr.responseText);
        	//console.log("xhr.responseXML=="+xhr.responseXML);
            if (xhr.readyState == 4) {
                var status = xhr.status;
                //console.log(status);
                if (status >= 200 && status < 300) {
                    options.success && options.success(xhr.responseText, xhr.responseXML);
                } else {
                    options.fail && options.fail(status);
                }
            }
        }
		
        //连接 和 发送 - 第二步
    	//if(options.type === "MOVE"){
    		//xhr.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
    	//}
    	xhr.open(options.type, options.url, true);
    	xhr.send(params);    
    }
	</script>
</html>
```
上面代码使用http://webdav.imaicloud.com进行测试。
```

