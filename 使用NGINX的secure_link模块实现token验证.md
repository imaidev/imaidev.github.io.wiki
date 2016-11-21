##概述
将用户认证拆分为三部分：
 1. 认证中心(IdP)验证用户凭据(如用户密码)，发放会话级令牌(token)，token写入cookie
 2. Nginx(反向代理)在转发用户请求前，检验cookie中的token是否有效，有效的才转发到应用(SP)
 3. 各应用(SP)从token中提取用户信息

这种方式的好处：各应用不需要检验token的有效性，直接读取token中信息，容易实现应用的无状态化。这种方式的前提，所有应用处于同一个主域里，否则无法共享cookie。  
Nginx和认证中心需要共享一个密码串(下文中的secret)，为了安全有时还需要定期更新密码串。

## 一个token的例子
dev.imaicloud.com的cookie例子：
```
Cookie:imaicloud_expires=1479695957832; imaicloud_payload=eyJhdWQiOiJ3d3cuaW1haWNsb3VkLmNvbSIsImlzcyI6ImlhbS5pbnNwdXIuY29tIiwiZXhwIjoxNDc5Njk1OTU3ODMyLCJpYXQiOjE0Nzk2OTQxNTc4MzIsImlkIjoicXUtaHp3UFFUa2FvNExyOG1KdDNDZyIsInVuYW1lIjoid2J3YW5nQGluc3B1ci5jb20iLCJ1aWQiOiJ3YndhbmdAaW5zcHVyLmNvbSIsInRudCI6Ik1TVHhLWWJGUUphNnZaekFzOFNNUkEiLCJncm91cCI6IiJ9; imaicloud_md5=LTKtZQmrdyhHxBKO4yL6yw; imaicloud_role=
```
上例中，imaicloud_是前缀，可以看到expires/payload/md5/role共4个部分。
上例中payload部分进行base64解码后：
```
{"aud":"www.imaicloud.com","iss":"iam.inspur.com","exp":1479695957832,"iat":1479694157832,"id":"qu-hzwPQTkao4Lr8mJt3Cg","uname":"wbwang@inspur.com","uid":"wbwang@inspur.com","tnt":"MSTxKYbFQJa6vZzAs8SMRA","group":""}
```
上述payload遵循了JWT标准，是技术中心的IAM（统一认证管理）的实现。也可以设计自己的实现。

## 使用token的目的

1. 可以传递用户上下文信息，如用户id、用户名称、角色、所属组织等，可以称为载荷(payload)
2. 含有数字签名（使用摘要算法，如MD5)，可以防止用户上下文被恶意修改
3. 应用可以不缓存用户上下文（变得无状态），直接从token中获取用户上下文。对水平伸缩有利

## token的传递方式分析
1. 使用cookie，即http头中的cookie域
2. 使用http头的Authorization域，这好像是OAuth标准，如Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA.adf4661fe6715ed
3. 使用url参数，如res.html?token=xxxxxx  
利用NGINX的secure_link模块，第1种和第3种都很容易支持。第2种可能也能实现。以cookie传递token的方式更流行。

## token的构成
token一般由三部分构成：时间戳(expires)、载荷(payload)、签名(md5)。有时为了实现授权，再增加角色(role)作为第4部分。  
角色也可以放在载荷中，但如果需要nginx控制权限，则需要放在载荷外面。因为载荷往往是base64编码的json串，Nginx难以解析它。  
Nginx的secure_link扩展模块支持上述算法，所以可以用来检验token的有效性。

### imaicloud的token标准
- imaicloud_expires = 过期时间（自1970年的毫秒数）
- imaicloud_payload = 载荷，是[base64url](http://tools.ietf.org/html/rfc4648#section-5)编码的字符串
- imaicloud_md5 = 数字签名，22个字符的md5结果
- imaicloud_role = 角色，如果多个则用"|"隔开。按说，角色应放在payload中，放在外面为了便于nginx解析

## 签名算法
伪代码：$md5=MD5($expires$payload$role $secret)  
注意$secret前面有个空格，算法格式需要与nginx的配置相一致。
### NGINX的配置文件写法
```
location /someresource/ {
    secure_link $cookie_imaicloud_md5,$cookie_imaicloud_expires;
    secure_link_md5 "$secure_link_expires$cookie_imaicloud_payload$cookie_imaicloud_role secret";

    if ($secure_link = "") {
        return 403;       # 表示签名不相符
    }

    if ($secure_link = "0") {
        return 410;       # 签名相符，但过期
    }

    if ($cookie_imaicloud_role !~* "\badmin\b") {
        return 401;        # 未经授权，当前的URL需要admin角色才可以访问
}
proxy_pass http://127.0.0.1:8000;     # token有效，中继到后台应用
}
```
上例中使用的签名算法是：
```
echo -n '2147483647payloadadmin secret' | \
    openssl md5 -binary | openssl base64 | tr +/ -_ | tr -d = 
```
其中2147483647是1970年以来的毫秒数，到2038-1-19 (GMT)过期。载荷字符串是'payload'，角色是admin，密码是'secret'。算法的输出结果：```8FvHpp_h1wzawohuW8KJqw```

验证时的cookie内容：imaicloud_expires=2147483647; imaicloud_md5=TX7ZNGJJNqtHviTmMr-DDQ; imaicloud_payload=payload; imaicloud_role=admin  

## 授权
以下nginx配置解决“基于角色的授权”问题：
```
    if ($cookie_imaicloud_role !~* "\badmin\b") {
        return 401;        # 未经授权，当前的URL需要admin角色才可以访问(正则表达式\b表示匹配单词的开始或结束)
```
当上述配置位于某个nginx配置文件的某个server（虚拟主机）的某个location（URL路径）下时，表示只有授权的角色才可以访问这些资源。

## 后续设想

密码（即上面的secret）需要NGINX和token的发放程序（如IAM）保持同步。从安全性考虑，可以每天更换一个密码。具体方法是日期当key，随机数当value，生成一批，共享给IAM和NGINX。为防止凌晨零点出现密码切换带来的昨天的token失效，需要使用昨天和今天的密码各检验一次，有一个有效即可。

载荷和内容和格式需要设计，如用户id、名称、类型、组织id等。内容可以使用json格式，但需要[base64url](http://tools.ietf.org/html/rfc4648#section-5)转码。

