token的检验依赖nginx，参考[使用NGINX的secure_link模块实现token验证](使用NGINX的secure_link模块实现token验证)。  
token的生成过程可分成两大步：用户登录和生成token。其中用户登录的检验依靠couchdb。另，使用couchdb管理角色，完成授权。
## 用户注册
couchdb内置了一个_users数据库存放所有用户，创建用户的服务如下，其中'org.couchdb.user'是couchdb规定的前缀。
```
curl -X PUT http://10.0.7.105:5984/_users/org.couchdb.user:jan \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     -d '{"name": "jan", "password": "apple", "roles": [], "type": "user"}'
```
## 用户登录
couchdb支持多种认证方式，这里使用它的cookie认证。