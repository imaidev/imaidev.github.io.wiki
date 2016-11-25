# 用户手册部分
### 概述
将IAM应用部署到imaicloud的容器环境中的步骤：  
 1. 应IAM的war包上传到网盘(disk.imaicloud.com)  
 2. 编制Docker镜像定义文件(github.com/imaidev/iam-web)  
 3. webhook触发imaicloud的docker构建、部署脚本  
 4. 用浏览器测试新部署的IAM(dev.imaicloud.com/iam/)  

### 1.war包的上传
imaicloud网盘的地址是[disk.imaicloud.com](http://disk.imaicloud.com)。目前网盘用户还没有和imaicloud的用户实现单点登录，所以需要自己登录(用户名口令：kevin/kevin)。iam.war放到iam目录下。在linux下iam目录的绝对路径是/var/owncloud/data/kevin/files/iam（容器卷会用到这个绝对路径）。  
iam.war的同一目录下可以定义jdbc.properties和datasource.xml，这两个文件会覆盖war中的同名文件。

### 2.编制Dockerfile
Dockerfile定义好后一般不用改。可以到github.com/imaidev/iam-web库的根目录下查看Dockerfile的内容，其中有从网盘上复制iam.war的命令。  
需要为iam-web库设置webhook，以便触发imaicloud的docker build。  
选择Github项目，"Settings"-"Webhooks & services"-"Add Webhook"按钮；输入"Payload URL"(Logstash服务URL( http://dev.imaicloud.com/lswebhook ))；"Content type"选择"application/json"选项；保存。  
对iam-web库下任意文件做个修改，以便触发webhook。
### 3.构建与部署
构建脚本会把iam-web库git clone到构建目录下，然后执行```docker build -t iam . ```。iam是生成的docker镜像id，最后的点(.)代表当前目录。构建日志放在网盘的logs目录下。  
部署脚本会利用```docker run```命令加载iam镜像，并利用10040端口提供http服务。imaicloud的nginx将```10.0.7.107:10040/iam/```反向代理到```dev.imaicloud.com/iam```。
### 4.测试IAM
通过浏览器访问```dev.imaicloud.com/iam```测试新部署的iam应用。  
如果要访问iam的mysql数据库或其他调试工作，可以用浏览器访问地址``` kevin.xtermjs.imaicloud.com```。xterm.js运行在同一虚拟机的另一个容器中。

# 管理员手册部分
## 原理
设置Github项目的Webhook服务URL，当Github项目每发生一次Push请求时，Logstash就会通过Github插件监听到该请求，针对Push请求，触发自动构建脚本(/gittmp/webhook.sh)，执行代码更新(git pull)、调用项目Docker构建脚本(build.sh)等操作。

## 设置
选择Github项目，"Settings"-"Webhooks & services"-"Add Webhook"按钮；输入"Payload URL"(Logstash服务URL( http://dev.imaicloud.com/lswebhook ))；"Content type"选择"application/json"选项；保存。

## logstash监听服务
监听来自github webhook的事件，经logstash过滤后，调用自动构建脚本webhook.sh，并使用github项目url和名称作为参数;
服务启动命令：
```
cd /opt/logstash/bin
./logstash  -f ../conf/github.conf
```
配置文件github.conf:
```
input{
    github{
        port=>9700
        codec=>"json"
    }
}
filter{
    json{source=>"message"}
    sleep{time=>"120"}
}
output{
    exec{command=>"/bin/sh /gittmp/webhook.sh %{repository[url]} %{repository[name]}"}
}
```

## 自动构建脚本
根据传递过来的github项目名称，进入指定目录，git pull远程项目，然后执行项目目录下的build脚本进行docker构建
```
#!/bin/sh

logfile="/gittmp/webhook_sh.log"
if [ ! -f "$logfile" ]; then
 touch "$logfile"
fi
cd /gittmp
echo ">>> 传入参数: $1 $2" >> $logfile
echo $1
echo $2
echo '>>> 进入github代码目录' >> $logfile

project=$(ls $2)
echo $project

if [ ! -d "$2" ]; then
else
        echo "已存在" >> $logfile
        rm -rf $2
fi
mkdir $2
cd $2
git init >> $logfile
pwd >> $logfile

echo '>>> 拉取github代码：git pull $1'  >> $logfile
result=$(git pull $1)
echo $result >> $logfile

echo '>>> 执行docker构建脚本' >> $logfile
chmod +x build.sh
source ./build.sh
```

## Dockerfile
在Github项目根目录下，创建Dockerfile文件，编写docker镜像build命令：
```
FROM tomcat:latest
RUN wget http://10.0.7.107:8082/remote.php/webdav/iam/iam.war?downloadStartSecret=eikkzlsf9jgd2i0wn4iiicnmi --http-user=kevin --http-password=kevin -O iam.war
RUN unzip iam.war -d /usr/local/tomcat/webapps/iam/
```

## Shell脚本
在Github项目根目录下，创建名称为build.sh的脚本文件，执行Docker镜像构建、容器停止、启动等后续操作
docker 容器启动时，可以通过指定挂载卷(-v host_path:container_path)使用宿主主机文件(目录、卷)在容器启动时覆盖容器文件(目录、卷)，例如：指定数据源配置文件jdbc.properties覆盖容器应用内的数据源配置文件：
```
#!/bin/bash

CID=$(docker ps | grep "iam" | awk '{print $1}')
echo $CID

touch /dockerlogs/iam-build.log
docker build -t iam . | tee /dockerlogs/iam-build.log
RESULT=$(cat /dockerlogs/iam-build.log | tail -n 1)
if [["$RESULT" != *Successfully*]];then
  exit -1
fi

if [ "$CID" != "" ];then
  docker stop $CID
  docker rm $CID
fi

#挂载jdbc.properties文件，动态配置数据源
docker run -d -p 10040:8080 -v /var/owncloud/data/kevin/files/iam/jdbc.properties:/usr/local/tomcat/webapps/iam/WEB-INF/classes/jdbc.properties -v /var/owncloud/data/kevin/files/iam/datasource.xml:/usr/local/tomcat/webapps/iam/WEB-INF/spring/datasource.xml iam
```

## 触发
上述操作完成后，github项目就可以实现Docker自动化部署
在github项目修改一个文件，然后提交，等待2分钟，在Docker服务器上就可以看到自动生成的Docker镜像和运行的Docker容器