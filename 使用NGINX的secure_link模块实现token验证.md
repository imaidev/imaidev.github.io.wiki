## 使用token的动机

1. 可以传递用户上下文信息，如用户id、用户名称、角色、所属组织等，可以称为载荷(payload)
2. 含有数字签名（使用摘要算法，如MD5)，可以防止用户上下文被恶意修改
3. 应用可以缓存用户上下文（变得无状态），直接从token中获取用户上下文。对水平伸缩有利

## token的传递方式
1. 使用cookie，即http头中的cookie域
2. 使用http头的Authorization域，这好像是OAuth标准，如Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA.adf4661fe6715ed
3. 使用url参数，如res.html?token=xxxxxx  
利用NGINX的secure_link模块，第1种和第3种都很容易支持。第2种可能也能实现。

## token的算法
linux下执行命令（openssl可能需要安装）：
```
echo -n '被散列的字符串' | openssl md5 -binary | openssl base64 | tr +/ -_ | tr -d =
```
(输出是一个22个字符的字符串，如TX7ZNGJJNqtHviTmMr-DDQ)  
缜密地设计'被散列的字符串'就可以实现对载荷的签名，如```'被散列的字符串'=过期时间+载荷+密码```

NGINX的secure_link扩展模块支持上述算法，所以可以用来检验token的有效性
## imaicloud的token标准
- imaicloud_expires = 过期时间（自1970年的毫秒数）
- imaicloud_payload = 载荷，是[base64url](http://tools.ietf.org/html/rfc4648#section-5)编码的字符串
- imaicloud_md5 = 数字签名，22个字符的md5结果

## NGINX的配置文件写法
```
location /someresource/ {
    secure_link $cookie_imaicloud_md5,$cookie_imaicloud_expires;
    secure_link_md5 "$secure_link_expires$cookie_imaicloud_payload secret";

    if ($secure_link = "") {
        return 403;       # 表示签名不相符
    }

    if ($secure_link = "0") {
        return 410;       # 签名相符，但过期
    }
proxy_pass http://jd.com;     # token有效，中继到后台应用
}
```
上例中使用的签名算法是：
```
echo -n '2147483647payload secret' | \
    openssl md5 -binary | openssl base64 | tr +/ -_ | tr -d = 
```
其中2147483647是1970年以来的毫秒数，到2038-1-19 (GMT)过期。载荷字符串是'payload'，密码是'secret'。算法的输出结果：```TX7ZNGJJNqtHviTmMr-DDQ```

验证时的cookie内容：imaicloud_expires=2147483647; imaicloud_md5=TX7ZNGJJNqtHviTmMr-DDQ; imaicloud_payload=payload

## 后续设想

密码应替换为租户的API key secret，但nginx如何获取？或者使用一样的密钥，需要和token的生成应用（IAM）保持密钥同步。

载荷格式需要设计。