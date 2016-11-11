##1、Service
###创建service
```
POST /api/app/{tenant}/services/ -d 'JSON字符串'
```
提交数据（JSON）：
* Name:自定义service名称，后端会加前缀-租户id，最终生成的service名称为"<租户id>__<自定义service名称>"
* TaskTemplate：
* + ContainerSpec：
 - Image：选择service的镜像
 - + Mounts：卷信息
   - Target:容器路径
   - Source：宿主主机卷
   - Env：环境变量，list，["env1=v1","env2=v2"...]

测试：
```
curl -H 'Content-type:application/json' \ 
-b 'itoken=eyJhbGciOiJOR0lOWE1ENSIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJ3d3cuaW1haWNsb3VkLmNvbSIsImlzcyI6ImlhbS5pbnNwdXIuY29tIiwiZXhwIjoxNDc3OTkwODU4NDE4LCJpYXQiOjE0Nzc5ODkwNTg0MTgsImlkIjoiZEo1eXZvSEtTcXFGbUdfaFkxT2wzUSIsInVuYW1lIjoiMTExQHFxLmNvbSIsInVpZCI6IjExMUBxcS5jb20iLCJ0bnQiOiJGV3ZkMmk3ZFJRR3R6TWVDRkNIRzV3IiwiZ3JvdXAiOiIifQ.BQcKI3Y9jYq33_Uu4s8W6Q' \ 
-X POST http://dev.imaicloud.com/dc/api/app/ukqkrj-nspxdh/services/create 
-d '{"Name":"service-tomcat__8080","TaskTemplate":{"ContainerSpec":{"Image":"tomcat"}}}'
```

