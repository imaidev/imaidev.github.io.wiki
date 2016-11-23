### 上传war包
通过[网盘](http://disk.imaicloud.com)上传war包。 目前网盘用户还没有和imaicloud的用户实现单点登录，所以需要自己登录(用户名口令：kevin/kevin)。可以放到iam目录下。iam目录的绝对路径是/var/owncloud/data/kevin/files/iam。如果启动的容器需要挂载卷(volume)，则会用到这个绝对路径。
### 通过终端xterm.js访问linux
将来imaicloud可以为每个用户启动一个xterm.js终端，现在只能手工访问。如kevin用户的终端地址是[http://kevin.xtermjs.imaicloud.com](http://kevin.xtermjs.imaicloud.com)。通过浏览器访问上述地址。
执行:
```
# cd /var/owncloud/data/kevin/files/iam
# ls -l
```
可以看到刚才上传的war包。
### 构建IAM的docker镜像
Dockerfile位于https://github.com/imaidev/iam-web。可以编辑这个文件，但一般不用改。