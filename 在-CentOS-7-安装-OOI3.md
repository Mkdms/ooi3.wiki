## 使用本文方法安装的系统：

> CentOS 7
### 前言
> 1. 此WIKI是 CentOS 7 下搭建 OOI 3 教程,请勿混淆！
> 1. 必须是日本的VPS或者是服务器.
> 1. 最好是重装一次 Centos 7.
> 1. 此教程是在原有教程的基础上,修改,细分.让教程更完整一些.适合新手上路.dalao请忽略本教程.

### 2. 在CentOS 7 上安装 OOI3 步骤
**2.1 检查更新**
```
yum update
```
**2.2 执行安装开发工具**
```
yum groupinstall "Development Tools" "Development Libraries"
```
**2.3 执行安装 Readline-devel**
```
yum -y install readline-devel
```
**2.4 执行安装 Python-setuptools & Easy_install**
```
yum install python-setuptools && easy_install pip
```
**2.5 执行安装 Supervisor**
```
yum install supervisor
```
**2.5.1 编辑 OOI.ini 文件**
```
vim /etc/supervisord.d/ooi.ini 
```
**编辑内容如下**
```
[program:ooi3]

command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py

environment=OOI_SECRET_KEY="需要自行生成32位数字字母组合的密钥"

directory=/srv/ooi3

autostart=true

autorestart=true

user=root
```
**保存退出**
#### 注： OOI_SECRET_KEY 需要自行生成32位数字字母组合，可 Google 随机密码生成
[不会使用 Vim 命令的同学可以点我](http://www.cnblogs.com/softwaretesting/archive/2011/07/12/2104435.html)

**2.6 安装 Openssl-Devel**

```
yum -y install openssl-devel
```

**2.7 进入 Opt 目录**

```
cd /opt
```

**2.7.1 下载 Python-3.4.3**

```
wget https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tgz
```

**2.7.2 解压 Python-3.4.3.tgz**

```
tar xzvf Python-3.4.3.tgz
```

**2.7.3 进入 Python 目录执行**
```
Cd Python-3.4.3

./configure --prefix=/opt/python3.4.3

make && make install

cd /
```

### 3. OOI 3 需要 Libffi-Devel 所以你需要添加第三方源码.
- **具体添加教程移步 Tuna**
- [**RepoForge (原RpmForge) 镜像使用帮助**](https://mirrors.tuna.tsinghua.edu.cn/help/repoforge/)

**3.1 添加完也执行完 Sudo yum makecache 后执行以下代码**
```
yum install libffi-devel
```
**3.2 执行 OOI3**

```
get ooi3 source code
```
**3.3 安装 Git**

```
yum install git
```
**3.4 进入目录依次执行**
```
cd /srv

git clone https://github.com/acgx/ooi3.git

/opt/python3.4.3/bin/pyvenv ooi3

cd ooi3

source bin/activate

pip install -U pip setuptools

pip install -r requirements.txt
```
### 4. 安装 Nginx 与配置
**4.1 建立 OOI3 Nginx 的配置文件**

```
vim /etc/nginx/conf.d/ooi3.conf
```
**4.2 写入以下 (  把 Localhost 改成自己绑定的域名.  )**

```
server {

    listen 80;

    server_name localhost;

    location = /favicon.ico {

    alias /srv/ooi3/static/img/favicon.ico; 

}

location ^~ /static/ {

    alias /srv/ooi3/static/; 

}

location ~ /kcs/resources/image/world/(.*).png$ {

proxy_connect_timeout 1m; proxy_read_timeout 1m; proxy_pass http://127.0.0.1:9999; 

}

location /kcs/ {

    proxy_pass http://203.104.209.102; 

}

location / {

gzip_vary on; gzip_proxied any; gzip_types text/html text/plain text/javascript text/css application/javascript; proxy_set_header Host $http_host; proxy_set_header X-Real-IP $remote_addr; proxy_set_header X-Scheme $scheme; proxy_connect_timeout 1m; proxy_read_timeout 1m; proxy_pass http://127.0.0.1:9999; 

}

access_log /var/log/nginx/ooi3.access.log;

error_log /var/log/nginx/ooi3.error.log;

}
```
**启动 Supervisord**

```
systemctl supervisord start
```

**保存退出**


**4.4 最后检测 Nginx 配置是否正确 没有问题再进行下一步**

```
nginx -t
```

**4.5 重启 Nginx & Supervisord 服务**

```
service nginx restart
service Supervisord restart
```

**4.6 如果还无法访问，则需配置一下 Linux 的防火墙。**

```
iptables -I INPUT 5 -i eth0 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
service Supervisord restart
```

```
systemctl disable firewalld
systemctl stop firewalld
yum install iptables-services
systemctl enable iptables
systemctl start iptables
iptables -F
service iptables save
```


**最后的最后附上**

```
Centos 7 的开机自启方式是 Systemctl enable 服务名
启动使用 Systemctl Start/Restart/Stop 服务名
或者Service 服务名 Start/Restart/Reload/Stop
```