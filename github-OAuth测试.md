github OAuth实现不支持[implicit grant type](https://github.com/settings/tokens/new)，仅支持标准的[authorization code grant type](https://tools.ietf.org/html/rfc6749#section-4.1)。  
测试sandstorm.io与github的OAuth授权是任何实现的。github的OAuth授权参考[这个文档](https://developer.github.com/v3/oauth/)。

访问[sandstorm.io]，首页上有登录按钮（假定已经注册过sandstorm的用户）。点击登录按钮，屏幕提示的登录方式中有“github login”的按钮。点击按钮后，发出的请求如下：
```
https://github.com/login/oauth/authorize?client_id=e70ac36adf3f539b6f73&scope=user%3Aemail&redirect_uri=https://oasis.sandstorm.io/_oauth/github&state=eyJsb2dpblN0eWxlIjoicmVkaXJlY3QiLCJjcmVkZW50aWFsVG9rZW4iOiJrSUQ1Z25NaXZKUF91VGU0YmMxRnJNVGRwa3hsbDV5dkNoTXFLa2tONEYtIiwiaXNDb3Jkb3ZhIjpmYWxzZSwicmVkaXJlY3RVcmwiOiJodHRwczovL29hc2lzLnNhbmRzdG9ybS5pby8ifQ==
```
将上面的state进行base64解码，发现内容是：
```
{"loginStyle":"redirect","credentialToken":"kID5gnMivJP_uTe4bc1FrMTdpkxll5yvChMqKkkN4F-","isCordova":false,"redirectUrl":"https://oasis.sandstorm.io/"}
```
state是个不可猜测的随机数，用来防止CSRF攻击。client_id是sandstorm向github申请的。这个请求的其他参数可参考[这个]。(https://developer.github.com/v3/oauth/#parameters)

sandstorm向github发出上述请求，github可能会弹出的页面有：
 - 弹出登录页面（如果用户还没有登录github）
 - 弹出授权页面（如果用户已经登录github，但没有授权过sandstorm）
如果用户已经登录github并且授权过sandstorm相应的scope权限，则会返回302响应：
```
Location:https://oasis.sandstorm.io/_oauth/github?code=5228a92e166798116623&state=eyJsb2dpblN0eWxlIjoicmVkaXJlY3QiLCJjcmVkZW50aWFsVG9rZW4iOiJrSUQ1Z25NaXZKUF91VGU0YmMxRnJNVGRwa3hsbDV5dkNoTXFLa2tONEYtIiwiaXNDb3Jkb3ZhIjpmYWxzZSwicmVkaXJlY3RVcmwiOiJodHRwczovL29hc2lzLnNhbmRzdG9ybS5pby8ifQ%3D%3D
```
相比之前的redirect_uri多出了一个code。这个code是个临时码，用来换取真正OAuth访问令牌(access token)。
按照github OAuth授权的[官方文档说明](https://developer.github.com/v3/oauth/#parameters-1)，换取访问令牌的请求是：
```
POST https://github.com/login/oauth/access_token
```
必须的参数有client_id，client_secret，code。由于要发送client_secret，导致这个请求只能由应用后台发出。没法访问sandstorm后台，所以就无法知道sandstorm是否发出了换取访问令牌的请求。  
换取访问令牌的响应是：
```
access_token=e72e16c7e42f292c6912e7710c838347ae178b4a&scope=user%2Cgist&token_type=bearer
```
访问令牌的两种使用方式：
```
$ curl -H "Authorization: token OAUTH-TOKEN" https://api.github.com
$ curl https://api.github.com/?access_token=OAUTH-TOKEN
```
### 注册应用
登录github后，访问这个链接可以注册应用：https://github.com/settings/applications/new。也可以在登录github后，在屏幕右上角的头像下菜单中通过连续点击```settings/OAuth Applications/Register a new application```来注册应用。  
注册应用后可以得到Client ID和Client Secret：
```
Client ID
671ee08a3de5bf9e93bb
Client Secret
0e9ca641c834756221b987c157833b3f*****9ba
```

### imaicloud.com中的github OAuth授权
在imaicloud的实现，github OAuth授权由IAM模块负责。IAM负责向github注册client_id，获得临时code，用code换取github访问令牌等。
imaicloud的一些应用，如contentedit，需要在网页上通过js访问github API。因此，需要IAM提供一个endpoint，可以通过cookie中IAM令牌换取相应的github访问令牌。