# 节点服务器的配置

## 在服务器上安装 docker

### 直接通过脚本安装

```
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
```

### CentoOS

1. 首先删掉所有现有的 docker（这步可省略吧）
``` shell
$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine
```

2、配置仓库。

``` shell
$ sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

$ sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

$ sudo yum install docker-ce

$ sudo systemctl start docker

$ sudo docker run hello-world
```


参见：https://docs.docker.com/install/linux/docker-ce/centos/


# docker

```
code 目录被设置成 submodule 了。
```

```
$ git clone https://github.com/wildflame/shadowsocks-manager-docker ## 将 code 目录要清空
$ docker-compose up -d
```

TODO: 将 ss-manager ss-server 与 shadowsocks-manager 解耦。

# code 目录

TODO: gulp 然后上传到 npm，生产环境直接运行 npm install -g shadowsocks-manager

```
$ git clone https://github.com/wildflame/shadowsocks-manager
```

# 节点，不使用 webgui 的 shadowsocks-manager

```
$ docker pull liukangxu/ssmgr
```

