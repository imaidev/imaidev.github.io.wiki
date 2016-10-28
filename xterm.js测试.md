有两种方式部署xterm.js：本地部署或容器方式。
## 本地部署xterm.js
1. 首先安装nodejs，xterm.js使用nodejs的npm工具安装和运行。
2. 下载xterm.js代码
```
git clone https://github.com/sourcelair/xterm.js.git
```
3. 切换当前目录到xterm.js，执行
```
npm install
npm start
```
会看到一些提示，如提示xterm.js监听了```0.0.0.0:3000```端口。用浏览器打开这个地址，如http://127.0.0.1:3000，就可以在浏览器上看到linux的命令行界面了，支持vi/vim等全屏程序。

## 用容器方式部署和运行xterm.js
直接运行：
```
docker run -p 3000:3000 threatresponse/xterm.js
```
以docker service方式运行：
```
docker service create --name xtermjs --network webb-network  threatresponse/xterm.js
```
用浏览器访问同样的地址就可以了。