[参考](https://github.com/joewalnes/websocketd/wiki/Ten-minute-tutorial)  
### 安装[websocketd](https://github.com/joewalnes/websocketd/wiki/Ten-second-tutorial)
websocketd是一个命令行工具。它可以封装已有的命令行程序，使命令行程序可以通过websocket来访问。[linux版下载地址](https://github.com/joewalnes/websocketd/releases/download/v0.2.12/websocketd-0.2.12-linux_amd64.zip)

解压后获得一个可执行程序websocketd。为了测试websocketd，编辑文件名一个count.sh的脚本：
```
#!/bin/bash
for ((COUNT = 1; COUNT <= 10; COUNT++)); do
  echo $COUNT
  sleep 1
done
```
执行这个脚本可以看到：
```
$ chmod +x count.sh
$ ./count.sh
1
2
3
4
5
6
7
8
9
10
```
用websocketd来启动该脚本：
```
$ ./websocketd --port=8086 ./count.sh
```
websocketd有内建的调试网页，但启动的时候需要加上 --devconsole参数：
```
$ ./websocketd --port=8086 --devconsole ./count.sh 
```
这时直接用浏览器访问地址```http://10.0.7.107:8086```就可以调出内建的调试网页。而网页内的js会连接到地址```ws://10.0.7.107:8086```，点击“对号”按钮就可以看到服务器上的计数了。
#### 自建网页测试websocketd
也可以找个通用的在线websocket测试工具，如```http://www.blue-zero.com/WebSocket/```。打开上述测试工具，输入```ws://10.0.7.107:8086```，点“连接”，就可以看到计数了。

还可以自己建个测试网页，用js来访问websocket服务。count.html:
```
<!DOCTYPE html>
<pre id="log"></pre>
<script>
  // helper function: log message to screen
  function log(msg) {
    document.getElementById('log').textContent += msg + '\n';
  }

  // setup websocket with callbacks
  var ws = new WebSocket('ws://10.0.7.107:8086/');
  ws.onopen = function() {
    log('CONNECT');
  };
  ws.onclose = function() {
    log('DISCONNECT');
  };
  ws.onmessage = function(event) {
    log('MESSAGE: ' + event.data);
  };
</script>
```
用浏览器打开这个count.html就可以看到计数了（即使使用file:// URL打开也可以）。
#### 使用wscat调试websocket
wscat是个nods.js实现的websocket调试工具。安装：
```
npm install -g wscat
```
ubuntu下运行```wscat --help```提示```/usr/bin/env: ‘node’: No such file or directory```。
原来在ubuntu下node.js叫nodejs而不是node。建立一个node符号连接：
```
ln -s /usr/bin/nodejs /usr/bin/node
```
使用wscat：
```
$ wscat -c ws://10.0.7.107:8086 
connected (press CTRL+C to quit)
< 1
< 2
< 3
（略）
```
### 以容器方式运行websocketd
```
$ docker pull thoom/pyresttest
$ docker run --rm -v $PWD:/tests thoom/pyresttest https://api.github.com examples/github_api_smoketest.yaml
```
docker镜像的源码地址: [thoom/pyresttest-docker]( https://github.com/thoom/pyresttest-docker)。  
[Dockerfile](https://hub.docker.com/r/thoom/pyresttest/~/dockerfile/)  

### 配置websocketd集群
在增加一个8087端口的websocket服务：
```
$ ./websocketd --port=8087 ./count.sh
```
配置nginx集群：
```
upstream websocketd {
    hash $request_uri;
    server 10.0.7.107:8086;
    server 10.0.7.107:8087;
        }
```
NGINX的hash指令表示了负载均衡算法是基于URL哈希。当URL中含有业务对象ID时，URL哈希可以根据业务ID将请求转发到固定的上游服务器。这种负载均衡方式很适合无状态的REST服务。
NGINX的location配置：
```
## websocketd 测试
location /websocketd/ {
    proxy_pass http://websocketd;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    }
```
对于imaicloud.com来说，上述location是配置在dev.imaicloud.com的443端口下。所以count.html的写法应是
```
  var ws = new WebSocket('wss://dev.imaicloud.com/websocketd-test.html');
```
count.html改名为websocketd-test.html。```wss://```表示这是一个启用了TLS的websocket服务。同http协议类似，ws://默认走80端口，而wss://走443端口。
### 用webocketd封装bash命令行
```
$ ./websocketd --port=8086 bash
```
这样就是可以通过websocket来与bash命令行交互了。
找个在线websocket测试工具，如```http://www.blue-zero.com/WebSocket/```
输入连接```wss://dev.imaicloud.com/websocketd```或```ws://10.0.7.107:8086```
连接成功后在“发送内容”窗口中输入```pwd```或```ls -l```等命令（别忘记点发送按钮），可以从右边的窗口看到bash命令的执行结果。如果高兴，甚至可以reboot或shutdown系统。

如果把websocketd放在docker容器中执行，则可以放心地让用户执行bash脚本，从而给用户一个linux沙箱。z

#### 用websocketd封装pyresttest(自动测试)
```
$ ./websocketd --port=8087  resttest.py http://webdav.imaicloud.com /home/webb/PyRestTest/webdav.yaml
$ wscat -c ws://192.168.1.142:8087
```
#### 用websocketd封装docker build
```
$ ./websocketd --port=8087 docker  build -t docker-whale /opt/docker-build/.
$ wscat -c ws://192.168.1.142:8087
```