# 常用命令
## 网络管理

#### ip命令

ip命令和ifconfig类似，但功能更强大，并旨在取代后者。ip命令是iproute2套件中的命令之一，iproute2套件里提供了许多增强功能的命令，用来取代老的net-tools套件。

> 查看IP地址:  
> ip addr show wlan0  
> ip address

> 查看路由：  
> ip route show  

> 激活停止网络接口：  
> sudo ip link set ppp0 down  
> sudo ip link set ppp0 up

> 查看帮助：  
> ip route help
