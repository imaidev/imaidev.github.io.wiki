### 利用git客户端创建github项目
```
$ cd /opt/webb3
$ echo "# wang2" >> README.md
$ git init   
```
执行后会在当前目录下创建```.git```目录。
```
$ git add README.md  
$ git commit -m "first commit"
```
如果不执行```git add```会提示```Untracked files: README.md```。
git commit只是把文件提交到本地库，如果要提交到远程需要执行git push：
```
$ git remote add origin https://github.com/wbwangk/wang2.git
$ git push -u origin master
```
上述命令成功后可以到github.com/wbwangk/wang2下去查看这个新建的库。

### 本地安装和运行github-pages
```
$ cd /opt/webb3
```
创建一个名为```Gemfile```的文件:
```
source 'https://rubygems.org'
gem 'github-pages', group: :jekyll_plugins
```
安装Jekyll和GitHub-Pages的gem依赖包:
```
$ bundle install
Fetching gem metadata from https://rubygems.org/............
```
启动github-pages本地服务：
```
$ bundle exec jekyll serve -H 192.168.1.123 -P 4000
```
如果不指定主机和端口，默认是127.0.0.1:4000。服务启动后用浏览器访问http://192.168.1.123:4000可以看到首页。
到```/opt/webb3```目录下，可以看到多了一个_site目录。jekyll是一个模板引擎，它可以把```/opt/webb3```目录下的jekyll模板文件和markdown文件转换为静态文档，放置到_site目录下。  
现在在/opt/webb3目录下建一个t.md文件：
```
## title
**bold**
[qq.com](qq.com)
```
然后到/opt/webb3/_site目录下看，发现多了一个t.html文件，这就是jekyll引擎转换出来的。可以用浏览器访问http://192.168.1.123/t.html可以看到t.md已经被转换为html格式了。

### bundler安装与iron-io/docs
这个项目的[README.md](https://github.com/iron-io/docs)中有安装说明。下面在ubuntu16下安装(share3)：
```
$ sudo apt-get install bundler
$ cd /opt/iron
$ git clone https://github.com/iron-io/docs.git && cd docs
$ bundle install
```
安装过程中报错，安装了以下包后错误解决：
```
$ sudo apt-get install pkg-config
$ sudo apt-get install libxslt-dev libxml2-dev
```
```bundle install```执行中提示不要用root权限安装，但有时如果不使用```sudo bundle install```会报错。  
启动文档服务：
```
$ bundle exec jekyll serve -H 192.168.1.123 -P 4001
```
如果不指定主机和端口号，默认是127.0.0.1:4000。用浏览器访问地址http://192.168.1.123:4001就可以看到文档界面了。
