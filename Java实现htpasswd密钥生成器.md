###下载Java工具类
[htpasswd-Md5Encoder.java](https://github.com/fogray/java-htpasswd/tree/master/htpasswd/Md5Encoder.java)
###调用方法
```
//Md5Encoder.encode(username, password)
String str = Md5Encoder.encode("user1", "123456a?");
System.out.println(str);
```
输出结果：user1:$apr1$fV6tx2UM$GS6yrbSjltI3n8unPWkSE0
