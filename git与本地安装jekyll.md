### 利用git客户端创建github项目
```
$ cd /opt/webb3
$ echo "# wang2" >> README.md
$ git init   
Initialized empty Git repository in /opt/webb3/.git/
```
执行后会在当前目录下创建```.git```目录。
```
$ git add README.md  
$ git commit -m "first commit"
[master (root-commit) 4f1d51e] first commit by webb
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```
如果不执行```git add```会提示```Untracked files: README.md```。
git commit只是把文件提交到本地库，如果要提交到远程需要执行git push：
```
$ git remote add origin https://github.com/wbwangk/wang2.git
$ git push -u origin master
Username for 'https://github.com': wbwangk
Password for 'https://wbwangk@github.com':
Counting objects: 3, done.
Writing objects: 100% (3/3), 216 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/wbwangk/wang2.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
```
上述命令成功后可以到github.com/wbwangk/wang2下去查看这个新建的库。

### 利用github-pages插件创建一个jekyll库
首先利用git客户端创建一个叫wang3新库
```
$ git init wang3
Initialized empty Git repository in /opt/wang3/.git/
$ cd wang3
$ git checkout -b gh-pages
Switched to a new branch 'gh-pages'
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
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies...
```
### https://github.com/iron-io/docs项目的本地部署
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
### https://github.com/wbwangk/wbwangk.github.io项目的本地部署
参考了github pages的[官方帮助文档](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/)。  
前面已经安装过bundler了。github pages要求ruby2.1以上。
```
$ ruby --version
ruby 2.3.1
```
将项目克隆到本地：
```
$ cd /opt
$ ls Gemfile
ls: cannot access 'Gemfile': No such file or directory
```
如果github pages项目下没有Gemfile就创建一个，文档内容是：
```
source 'https://rubygems.org'
gem 'github-pages', group: :jekyll_plugins
```
如果项目的Gemfile已经存在了，就把上述内容附加上去。然后执行：
```
$ sudo bundle install
```
上述install会将github-pages这个gem模块安装到本地。jekyll引擎使用ruby语言实现，gem是ruby的模块。实测如果不加sudo会报错。
下面的命令会生成jekyll站点文件：
```
$ jekyll -v
jekyll 3.3.1
$ sudo jekyll _3.3.1_ jekyll-webb
```
上述命令会创建一个```/opt/jekyll-webb```的目录。