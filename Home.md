
ShadowsocksR
===========

***



> 这是一个安装教程

服务器
------

### 安装源码

Debian / Ubuntu:

    apt-get install git
    git clone https://github.com/NuoyeHub/SSRBACKUP.git

CentOS:

    yum install git
    git clone https://github.com/NuoyeHub/SSRBACKUP.git

Windows:

    git clone https://github.com/NuoyeHub/SSRBACKUP.git  

### 安装Python 

CentOS:

    yum -y install python-pip  

Debian/Ubuntu

    apt-get update
    apt-get install python-pip

### 配置

根目录 "cd ~/SSRBACKUP"  
子目录 "cd ~/SSRBACKUP", 打开位置:

    bash initcfg.sh

移动到 "cd ~/SSRBACKUP/shadowsocks", 打开:

    python server.py -p 80 -k 1036 -m none -O auth_chain_a -o plain   
`#说明：-p 端口 -k 密码  -m 加密方式 -O 协议插件 -o 混淆插件,注意协议插件是大写的‘o’`

后台运行

    python server.py -p 80 -k 1036 -m none -O auth_chain_a -o plain -d start

通过`-h`检查所有选项。

您也可以使用配置文件（推荐），移动到“〜/ SSRBACKUP”并编辑文件“user-config.json”， 

    “server_port”:8388,        //端口
    “password”:”password”,     //密码
    “protocol”:”origin”,       //协议插件
    “obfs”:”http_simple”,      //混淆插件
    “method”:”aes-256-cfb”,    //加密方式
```
{
    "server": "0.0.0.0",
    "server_ipv6": "::",
    "server_port": 80,
    "local_address": "127.0.0.1",
    "local_port": 1080,

    "password": "1036",
    "method": "none",
    "protocol": "auth_chain_a",
    "protocol_param": "",
    "obfs": "plain",
    "obfs_param": "",
    "speed_limit_per_con": 0,
    "speed_limit_per_user": 0,

    "additional_ports" : {}, // only works under multi-user mode
    "additional_ports_only" : false, // only works under multi-user mode
    "timeout": 120,
    "udp_timeout": 60,
    "dns_ipv6": false,
    "connect_verbose_info": 0,
    "redirect": "",
    "fast_open": false
}
```

然后再次移动到“〜/ SSRBACKUP / shadowsocks”，运行：

    python server.py

多端口配置

示例：

```
{
    "server": "0.0.0.0", 
    "server_ipv6": "::", 
    "local_address": "127.0.0.1", 
    "local_port": 1080, 
    "port_password":{ 
        "8888":"password1", 
        "9999":"password2", 
        "2333":"password3" 
    }, 
    "timeout": 120, 
    "udp_timeout": 60, 
    "method": "aes-128-ctr", 
    "protocol": "auth_aes128_md5", 
    "protocol_param": "", 
    "obfs": "tls1.2_ticket_auth_compatible", 
    "obfs_param": "", 
    "speed_limit_per_con": 0, 
    "speed_limit_per_user": 0, 
    "dns_ipv6": false, 
    "connect_verbose_info": 0, 
    "redirect": "", 
    "fast_open": false 
}  
```
 

为每个端口配置不同的混淆协议：

```
{
    "server":"0.0.0.0",
    "server_ipv6":"::",
    "local_address":"127.0.0.1",
    "local_port":1080,
    "port_password":{
        "8388":{"protocol":"auth_simple", "password":"abcde", "obfs":"http_simple", "obfs_param":""},
        "8389":{"protocol":"origin", "password":"abcde"}
    },
    "timeout":300,
    "method":"aes-128-ctr",
    "protocol": "auth_aes128_md5",
    "protocol_param": "",
    "obfs": "tls1.2_ticket_auth_compatible",
    "obfs_param": "",
    "speed_limit_per_con": 0,
    "speed_limit_per_user": 0,
    "redirect": "",
    "dns_ipv6": false,
    "fast_open": false,
    "workers": 1
} 
```

后台运行:

    ./logrun.sh

停止:

    ./stop.sh

查看日志:

    ./tail.sh
------------------------
运行子目录内的server.py：

    python server.py

如果要在后台运行：

    python server.py -d start

如果要停止/重启：

    python server.py -d stop/restart

查看日志：

    tail -f /var/log/shadowsocksr.log

防火墙
=====

### 开启防火墙对应的端口

CentOS7

    firewall-cmd --add-port=监听的端口号/tcp --permanent && firewall-cmd --reload 

Ubuntu16

    sudo ufw allow 监听的端口号 

为了图方便也可以选择关闭防火墙，关闭防火墙的命令如下。但是十分不建议那样做

### 临时禁用防火墙

    CentOS7:  service firewalld stop 
    CentOS6:  service iptables stop 
    Ubuntu16  service ufw stop 

### 永久禁用系统防火墙

    CentOS7:  systemctl disable firewalld
    Ubuntu16: systemctl disable ufw 

