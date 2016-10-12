## 组件服务的部署

imaicloud.com的NginX服务器内网地址是10.0.9.105，NginX的安装位置是/opt/nginx。新接入的组件服务一般要修改nginx配置文件。通过修改nginx配置文件，可以定义组件服务的URI、创建集群等。  

imaicloud.com使用let's encrypt提供的[免费https证书](免费https证书)，该证书体系不支持**通配符二级域名**。如果新接入的组件服务使用了二级域名（如ocs.imaicloud.com），需要重新申请https证书（renew）。

以下假定组件服务已经部署好，通过浏览器可以访问服务服务，但界面、用户（租户）等还没有集成到imaicloud.com。

## 界面集成
imaicloud.com的首页位于[https://github.com/imaidev/imaidev.github.io](https://github.com/imaidev/imaidev.github.io)。首页文件是index.md，页眉文件是_includes/header.html。
##### 入口菜单
新接入的组件服务要通过修改首页文件，把服务入口链接放到首页。例如：
```
   <a class="btn btn-success" href="http://ocs.imaicloud.com" role="button">在线客服 &raquo;</a></p>
```
组件服务开发者需要注册github账号，加入imaidev这个组织，获得权限修改index.md。组件服务的前端代码、使用文档等也需要放到imaidev组织下组件自己的库中。

##### 直接include页眉
imaicloud.com的页眉文件是_includes/header.html，如果接入的组件服务的前端是使用github pages体系实现的，直接在组件自己的github库中include这个文件即可。

##### 手工模仿页眉
如果组件服务的前端框架自成体系，则需要手工模仿imaicloud的页眉。需要组件服务网页在右上角放置下列代码，以便引入imaicloud的头像菜单。
```
<li id="userInfo" class="dropdown dropdown-user">
   <script src="https://dev.imaicloud.com/iam-web/skins/js/embed.js"></script>
</li>
```
还需要将imaicloud页眉的其他关键链接加入组件服务的页眉中，如回到首页、文档中心等。

## 用户上下文
imaicloud.com的用户认证使用的技术中心开发的IAM组件，IAM组件前端库位于(github.com/imaidev/iam-web)。

用户登录后，IAM在cookie中写入了下列用户上下文信息：
- imaicloud_expires = 过期时间（自1970年的毫秒数）
- imaicloud_payload = 载荷，是[base64url](http://tools.ietf.org/html/rfc4648#section-5)编码的字符串
- imaicloud_md5 = 数字签名，22个字符的md5结果
- imaicloud_role = 角色，如果多个则用"|"隔开

其中imaicloud_payload是JWT格式的token，base64解码后的例子：
```
{"aud":"www.imaicloud.com","iss":"iam.inspur.com","exp":1476252401365,"iat":1476250601365,"id":"zJ0cvSPpSpKz_I0KsKk3nw","uname":"wbwang@inspur.com","uid":"wbwang@inspur.com","tnt":"EduZl3x0QzOzcVhmwUq2JA","group":""}
```
imaicloud_expires、imaicloud_md5、imaicloud_role这三个键值对只是为了方便Nginx解析用户信息，与imaicloud_payload中的信息重复。
无论js还是后台程序都可以从imaicloud_payload中获取用户上下文信息。


