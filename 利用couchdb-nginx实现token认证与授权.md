token的检验依赖nginx，参考[使用NGINX的secure_link模块实现token验证](使用NGINX的secure_link模块实现token验证)。  
token的生成过程可分成两大步：用户登录和生成token。其中用户登录的检验依靠couchdb。另，使用couchdb管理角色，完成授权。
## 用户注册
couchdb内置了一个_users数据库存放所有用户，创建用户的服务如下，其中'org.couchdb.user'是couchdb规定的前缀。
```
curl -X PUT https://dev.imaicloud.com/couchdb/_users/org.couchdb.user:jan \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     -d '{"name": "jan", "password": "apple", "roles": [], "type": "user"}'
```
## 用户登录
couchdb支持多种认证方式，这里使用它的cookie认证。  
```
curl -vX POST https://dev.imaicloud.com/couchdb/_session \
       -H 'Content-Type:application/x-www-form-urlencoded' \
       -d 'name=anna&password=secret'
```
登录后couchdb会在用户cookie中写入会话标识（类似jsessionid）。登录响应相关内容：  
```
Set-Cookie: AuthSession=amFuOjU3ODY0NzU1Otyly0ka4T1Y5FGB0Q8yfZGfmvbq;
```

## 取用户信息
登录后就可以利用cookie中```AuthSession```来获取用户信息了，含授权信息。取用户信息的请求：  
```
curl -vX GET https://dev.imaicloud.com/couchdb/_users/org.couchdb.user:jan \
      --cookie AuthSession=amFuOjU3ODY0NzU1Otyly0ka4T1Y5FGB0Q8yfZGfmvbq
```
响应如下：

