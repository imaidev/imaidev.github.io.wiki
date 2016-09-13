### 租户注册
通过租户注册界面，录入邮箱和密码，提交后系统会：
1. 创建一个租户(tenant)
2. 创建一个租户下的默认目录(directory)：IAM-Admin
3. 在IAM-Admin目录下使用界面录入的邮箱和密码创建了一个用户(account)

### 获取apikey
1. 通过登录界面输入租户id、用户id、密码登录系统
2. 进入apikey管理界面，可查看、禁用、删除、新建apikey
3. 新建一个apikey，包括apikey-id和apikey-secret，提示用户保存好apikey
4. 系统保存apikey
后续使用变量$IAM_APIKEY_ID表示apikey id，变量$IAM_APIKEY_SECRET表示apikey secret
export是linux设置环境变量的命令，[curl]()是常用的
### 使用apikey获取租户内码
```
$ export IAM_APIKEY_ID=xxxx IAM_APIKEY_SECRET=xxxxx
$ curl --user $IAM_APIKEY_ID:$IAM_APIKEY_SECRET \
-H 'content-type: application/json' \
"https://dev.imaicloud.com/iam/api/v1/tenant/current"
```
因租户内码是多数API都用到的，所以上述请求往往在应用初始化的时候用到。
### 创建用户
```
$ export IAM_APIKEY_ID=xxxx IAM_APIKEY_SECRET=xxxxx
$ curl --user $IAM_APIKEY_ID:$IAM_APIKEY_SECRET \
-H 'Content-Type: application/json' -XPOST https://dev.imaicloud.com/iam/api/v1/accounts \
-d '{ "email":"wbwang@inspur.com",   "password":"123",  "status":"enabled",  "username":"wbwang" }'
```
