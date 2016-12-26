[github官方API文档地址](https://developer.github.com/v3/repos/contents/)，下面基本就是根据官方文档做的测试。  
### 取README
```
GET /repos/:owner/:repo/readme
```
测试：
```
$ curl -i https://api.github.com/repos/wbwangk/wbwangk.github.io/readme
```
返回一堆json格式的响应，Content-Type是application/json。  
wbwangk是github用户id(:owner)，wbwangk.github.io是库名(:repo)。从响应看，各个请求实际返回的是文档：```https://github.com/wbwangk/wbwangk.github.io/blob/master/README.md```  
### 取内容
```
GET /repos/:owner/:repo/contents/:path
```
首先到这个[地址](https://github.com/wbwangk/wbwangk.github.io)取看一下库中内容。然后测试：
```
$ curl -i https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.md
```
:path可以是文件或目录，上面的:path是```/test.md```。
curl加上-i参数可以看到http请求头的内容。可以看到响应默认Content-Type是application/json。  
### 定制媒体类型(media types)
支持两种定制媒体类型：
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
```
PUT /repos/:owner/:repo/contents/:path
```
```
$ curl -X PUT https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.json \
            -d '{"message": "my commit message", "committer": {"name": "wbwangk",  "email": "javacup00@163.com"  }, "content": "bXkgbmV3IGZpbGUgY29udGVudHM="}'
```

## 更新文件
基本上与创建文件的API相同，只是输入的json串中多了一个"sha"对象，为要更新的文件哈希值。这个sha可以通过“取内容”的API返回。
```
PUT /repos/:owner/:repo/contents/:path
```
```
$ curl -X PUT 'https://api.github.com/repos/wbwangk/wbwangk.github.io/contents/test.md' \
     -d '{"message": "my commit message2",  "committer": {"name": "wbwangk", "email": "javacup00@163.com" }, \
  "content": "bXkgdXBkYXRlZCBmaWxlIGNvbnRlbnRz", "sha": "1fe562cfeaf28f2b7345e2f94e8676bc581a7a18"}'
```