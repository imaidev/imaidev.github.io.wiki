[github官方API文档地址](https://developer.github.com/v3/repos/contents/)，下面基本就是根据官方文档做的测试。  
参照官方文档```:owner```表示github用户(例如wbwangk)，```:repo```表示库(例如wbwangk.github.io)，```:path```表示库内路径。  
调用github API需要认证，可参考[这个文档](https://developer.github.com/v3/#authentication)，在本文中采用三种认证方法中最简单的基础认证，即：  
```
$ curl -u "username:$PASSWD" https://api.github.com
$ curl -H "Authorization:Basic $BASE64(username:$passwd)" https://api.github.com
```
上述代码中的```$PASSWD```是环境变量，指用户的github密码，下同。可以通过下面的代码设置：
```
$ export PASSWD=密码
```
username只开发者登录github的用户id，密码即登录gihub的密码。$BASE64()是个伪代码，只把括号里面的内容进行base64编码([参考](https://github.com/imaidev/imaidev.github.io/wiki/http%E5%9F%BA%E7%A1%80%E8%AE%A4%E8%AF%81%E4%B8%8Eimaicloud))。
### 取内容
取开源库的内容不需要认证。
```
GET /repos/:owner/:repo/contents/:path
```
可以先到这个[地址](https://github.com/wbwangk/wbwangk.github.io)取看一下库中内容。然后再测试：
```
$ curl -i https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.md
```
:path可以是文件或目录，上面的:path是```/test.md```。
curl加上-i参数可以看到http请求头的内容。可以看到响应默认Content-Type是application/json。返回值中的sha在后面的更新或删除文件时会用到。
### 定制媒体类型(media types)
github API支持两种定制媒体类型：
```
application/vnd.github.VERSION.raw
application/vnd.github.VERSION.html
```
raw是文件的原始编码，如MarkDown或ASCII文件；html是渲染后的```.html```。  
### 取内容(按定制媒体类型)
首先，测试取文件的原始内容：
```
$ curl -i -H "Accept: application/vnd.github.VERSION.raw" https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.md
```
可以看到```Content-Type: application/vnd.github.VERSION.raw; charset=utf-8```。下面显示test.md的原始内容：
```
### title
contents is here！
[href test](qq.com)
```
然后，测试取渲染后的html内容：
```
$ curl -i -H "Accept: application/vnd.github.VERSION.html" https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.md
```
可以看到```Content-Type: application/vnd.github.VERSION.html; charset=utf-8```。下面显示test.md解析形成的html内容：
```
<div class="announce instapaper_body md" data-path="test.md" id="file"><article class="markdown-body entry-content" itemprop="text"><h2><a id="user-content-title" class="anchor" href="#title" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>title</h2>

<p>contents is here！
<a href="qq.com">href test</a></p>
</article></div>
```
### 创建文件
创建文件就需要认证了，需要在curl命令上增加-u参数。
```
PUT /repos/:owner/:repo/contents/:path
```
```
$ curl -u "wbwangk:$PASSWD" -X PUT https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.txt \
            -d '{"message": "my commit message", "committer": {"name": "wbwangk",  "email": "javacup00@163.com"  }, "content": "bXkgbmV3IGZpbGUgY29udGVudHM="}'
```
使用token方式认证的请求：
```
$ curl -X PUT https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test00.txt \
  -H "Authorization: token 5b8010f9058e6a4cf6348661d9f8cc*****95e0e"  \
            -d '{"message": "my commit message", "committer": {"name": "wbwangk",  "email": "javacup00@163.com"  }, "content": "bXkgbmV3IGZpbGUgY29udGVudHM="}'
```
### 更新文件
基本上与创建文件的API相同，只是输入的json串中多了一个"sha"对象，为要更新的文件哈希值。这个sha可以通过“取内容”的API返回。
```
PUT /repos/:owner/:repo/contents/:path
```
```
$ curl -u "wbwangk:$PASSWD" -X PUT 'https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.txt' \
     -d '{"message": "my commit message2",  "committer": {"name": "wbwangk", "email": "javacup00@163.com" }, "content": "bXkgdXBkYXRlZCBmaWxlIGNvbnRlbnRz", "sha": "1fe562cfeaf28f2b7345e2f94e8676bc581a7a18"}'
```
### 删除文件
```
DELETE /repos/:owner/:repo/contents/:path
```
```
$ curl  -u "wbwangk:$PASSWD" -X DELETE 'https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.txt' \
     -d '{"message": "my commit message3",  "committer": {"name": "wbwangk", "email": "javacup00@163.com" }, "sha": "1fe562cfeaf28f2b7345e2f94e8676bc581a7a18"}'
```

### 利用token认证访问github文件API
前面一直使用基础认证方式访问github API，在实际使用时更多的使用gihtub OAuth授权取得access token，然后使用token认证访问github API。具体的参考[github OAuth测试](github OAuth测试)。
token认证的测试代码如下：
```
$ export GITHUB_TOKEN=81b99d09ae5c79eca69ba1cdbe46a7*****5e83d
$ curl -H "Authorization: token $GITHUB_TOKEN" -X DELETE 'https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.txt' \
     -d '{"message": "my commit message3",  "committer": {"name": "wbwangk", "email": "javacup00@163.com" }, "sha": "1fe562cfeaf28f2b7345e2f94e8676bc581a7a18"}'
```
需要注意的是，上述代码中使用了环境变量GITHUB_TOKEN，引用环境变量必须使用双引号标记字符串。