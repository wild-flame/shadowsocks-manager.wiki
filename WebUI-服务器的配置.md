首先在本地将配置文件写好。



# docker

在服务器上安装 docker

```
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh && rm -f get-docker.sh

# if docker is not running 
systemctl start docker

# if docker-compose need updating 
sudo curl -L https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```

```
$ git clone https://github.com/wild-flame/shadowsocks-manager-docker // 将 code 目录要清空
$ docker-compose up -d
```

TODO: 将 ss-manager ss-server 与 shadowsocks-manager 解耦。

# code 目录

TODO: gulp 然后上传到 npm，生产环境直接运行 npm install -g shadowsocks-manager

```
$ git clone https://github.com/wild-flame/shadowsocks-manager
```

修改 supervisor 的配置，运行 ssmgr 

# nginx 服务器的配置 



