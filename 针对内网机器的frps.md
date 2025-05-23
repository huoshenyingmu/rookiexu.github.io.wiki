### 配置frps
```
#下载
https://github.com/fatedier/frp/releases
cd /usr/local/src
wget https://github.com/fatedier/frp/releases/download/v0.62.1/frp_0.62.1_linux_amd64.tar.gz
tar -zxvf frp_0.62.1_linux_amd64.tar.gz
mv frp_0.62.1_linux_amd64 ../frp_0.62.1
cd ../frp_0.62.1
```
```
#服务端配置
cat > frps.toml << EOF
bindPort = 7000

# 认证配置（必须设置）
auth.method = "token"  # 认证方式
auth.token = "Hnn1207@x"  # 客户端需匹配的令牌


# 可选：Web管理面板
# 方便可视化端口的连接情况
webServer.addr = "0.0.0.0"
webServer.port = 7500
webServer.user = "admin"
webServer.password = "Hnn1207@x"
EOF

#启动服务端
nohup ./frps -c frps.toml &

#注释：需要开启的端口
7000
7500
```
```
#客户端配置
cd /usr/local/src
wget https://github.com/fatedier/frp/releases/download/v0.62.1/frp_0.62.1_linux_amd64.tar.gz
tar -zxvf frp_0.62.1_linux_amd64.tar.gz
mv frp_0.62.1_linux_amd64 ../frp_0.62.1
cd ../frp_0.62.1
cat > client.toml << EOF
serverAddr = "47.110.128.45" # 你的云服务器公网ip
serverPort = 7000 # bindPort

# 认证配置
auth.method = "token"
auth.token = "Hnn1207@x"  # 与服务端 token 一致

# 端口映射关系
[[proxies]]
name = "my-ssh" # 命名
type = "tcp" # 类型
localIP = "127.0.0.1"
localPort = 22 # 本地端口
remotePort = 6800 # 服务端的端口

# 可以定义多组端口关系
[[proxies]]
name = "container1"
type = "tcp"
localIP = "127.0.0.1"
localPort = 7801
remotePort = 6801
EOF

#启动客户端
nohup ./frpc -c client.toml &
```
此时在[http](http://服务端公网地址:7500/static/#/proxies/tcp)，可以看到已经有服务注册上来了