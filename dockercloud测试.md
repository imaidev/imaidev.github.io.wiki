docker cloud agent会安装自己docker引擎，如果安装过标准版的docker引擎，agent会先卸载它然后再安装自己版本的docker引擎。
dockerlcoud的配置文件位于：/etc/dockercloud/agent。其中dockercloud-agent.conf:
```
{"CertCommonName":"74ffcdb6-0a34-4566-8802-009bbdb9836d.node.dockerapp.io","DockerHost":"tcp://0.0.0.0:2375","Host":"https://cloud.docker.com/","Token":"9d25a5c5265f4dec9fbf388db3c84cb9","UUID":"74ffcdb6-0a34-4566-8802-009bbdb9836d","DockerOpts":""}
```
上述部分配置可以被命令行覆盖，覆盖指令可以通过执行doockercloud-agent -h查看：
```
$ dockercloud-agent -h
Usage of dockercloud-agent:
  -debug
        Enable debug mode
  -docker-host string
        Override 'DockerHost'
  -docker-opts string
        Add additional flags to run docker daemon
  -host string
        Override 'Host' in the configuration file
  -ngrok-host string
        ngrok host for NAT tunneling
  -skip-nat-tunnel
        Skip NAT tunnel
  -standalone
        Standalone mode, skipping reg with Docker Cloud
  -stdout
        Print log to stdout
  -token string
        Override 'Token' in the configuration file
  -uuid string
        Override 'UUID'  in the configuration file
  -v    show version
   set: Set items in the config file and exit, supported items
          CertCommonName="xxx"
          DockerHost="xxx"
          Host="xxx"
          Token="xxx"
          UUID="xxx"
          DockerOpts="xxx"
```
同目录下ngrok.conf：
```
server_addr: tunnel01.cloud.docker.com:4443
trust_host_root_certs: false
inspect_addr: "disabled"
```
ngrok是一种虚拟网络技术，可以打通内网机器与互联网的通讯。

日志位于/var/log/dockercloud/:
- agent.log 是dockercloud-agent的日志
- docker.log 是Docker daemon日志