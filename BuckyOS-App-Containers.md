这里收集一些，经过验证可以使用buckycli手工添加的docker container.

## buckycli 添加任意app的方法
准备buckycli工具
buckycli工具可以运行在任意平台上
在~/.buckycli 目录下，有user_copnfig和私钥

准备镜像：
- 准备docker container的url 
- 了解启动参数中的挂载部分
- 了解启动参数中的网络映射部分



基于上述准备工作，准备好配置文件
运行buckycli命令（）

运行成功后稍等一会，然后可以通过
appid-userid.web3.buckyos.ai 访问

## 已经验证过的docker container
### HomeAssistant
- config (home-assistant.json)
```
{
    "app_id": "home-assistant",
    "app_name": "Home Assistant",
    "version": "*",
    "author": "home-assistant",
    "description": "This is home-assistant",
    "docker_image": "homeassistant/home-assistant",
    "data_mount_point": {
        "/config":  "homeassistant/config/"
    },
    "tcp_ports":{"www":8123},
    "container_param": "-v /run/dbus:/run/dbus:ro -v /etc/localtime:/etc/localtime:ro --network=host --privileged"
}
```

- command
```
buckycli app --create path_to_home-assistant.json
```
然后通过ip:8123访问。

### ComfyUI

### n8n
- config (n8n.json)
```
{
    "app_id": "n8n",
    "app_name": "n8n",
    "version": "*",
    "author": "n8nio",
    "description": "This is n8n",
    "docker_image": "docker.n8n.io/n8nio/n8n",
    "data_mount_point": {
        "/home/node/.n8n/" :  "n8n/data/"
    },
    "tcp_ports": {
        "www": 80
    },
    "container_param": "-e N8N_SECURE_COOKIE=false -e N8N_PORT=80"
}
```
- command
```
buckycli app --create path_to_n8n.json
```

### seafile 
https://cloud.seafile.com/published/seafile-manual-cn.md
