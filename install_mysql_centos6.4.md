[toc]

# 参考
```
https://www.aliyun.com/jiaocheng/1173492.html
```

# 操作系统
``` 
CentOS release 6.4 (Final)
```

# 环境清单
```
主机1: 内网: 192.168.1.111   外网: 127.0.0.1   
```


# 添加安装用户
```
># groupadd -g 3306 mysql 
># useradd -u 3306 -g mysql -m -s /bin/bash mysql
># echo mysql | passwd  mysql --stdin  
```
 
# sudo配置
```
># visudo   #在对应位置添加下列内容
# add by ayee at 20180829  #第98行
mysql           ALL=(ALL)       ALL
# add by ayee at 20180829
# %mysql        ALL=(root)      NOPASSWD: ALL
```

# 查看CentOS自带mysql是否已安装。
```
># sudo yum list installed | grep mysql
mysql-libs.x86_64                5.1.66-2.el6_3  @anaconda-CentOS-201303020151.x86_64/6.4
```


# 若有自带安装的mysql，卸载CentOS系统自带mysql数据库
```
># sudo yum -y remove mysql-libs.x86_64
># sudo yum list installed | grep mysql
```

# 查看yum库上的mysql版本信息(CentOS系统需要正常连接网络)
```
># sudo yum list | grep mysql
```


# 获取下载源
```
># sudo wget -i -c https://dev.mysql.com/get/mysql57-community-release-el6-11.noarch.rpm     #适配centos 6.X
##># sudo wget -i -c http://dev.mysql.com/get/mysql57-community-release-el7-10.noarch.rpm    #适配centos 7.X

># sudo yum clean all
># sudo yum -y install mysql57-community-release-el6-11.noarch.rpm         #适配centos 6.X
##># sudo yum -y install mysql57-community-release-el7-10.noarch.rpm       #适配centos 7.X
```
	
# 检查mysql源是否安装成功
```
># sudo yum repolist enabled | grep "mysql.*-community.*"
```

# 选择安装的mysql版本
```
看到上图所示表示安装成功。 
可以修改vim /etc/yum.repos.d/mysql-community.repo源，改变默认安装的mysql版本。
比如要安装5.5版本，将5.7源的enabled=1改成enabled=0。然后再将5.5源的enabled=0改成enabled=1即可。
改完之后的效果如下所示：

># sudo vim /etc/yum.repos.d/mysql-community.repo
[mysql55-community]
name=MySQL 5.5 Community Server
baseurl=http://repo.mysql.com/yum/mysql-5.5-community/el/7/$basearch/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql
```

# 安装的mysql
```
我选择的是默认5.5版本
># sudo yum -y install mysql-community-server
```

## 配置默认编码为utf-8
```
>$ sudo vi /etc/my.cnf   #指定位置添加
[mysqld]
datadir=/home/mysql/data
	
lower_case_table_names=1
character_set_server=utf8
init_connect='SET NAMES utf8'
port=3367
	
[client]
port=3367
```	
## 确认mysql编码
```
>$ sudo service mysqld restart
>$ sudo mysql -uroot -p
mysql> status
	
mysql> show global variables like 'port';
	
mysql> show global variables like '%lower_case%';
	
	
默认配置文件路径： 
配置文件：/etc/my.cnf 
日志文件：/var/log/mysqld.log 
socket文件：/var/run/mysqld/mysqld.pid
```

# 启动mysql服务并查看状态
```
># sudo service mysqld start
># sudo service mysqld status
##># sudo systemctl  start  mysqld.service
##># sudo systemctl  status mysqld.service
```

# 设置mysql密码
```
获取首次启动mysql会给一个临时密码
># grep "password" /var/log/mysqld.log  #查看临时密码
```

# 登陆mysql并修改密码
```
>$ sudo mysql -uroot -p
mysql> SET PASSWORD = PASSWORD('123456');                                    # mysql 5.5 操作
## mysql> set global validate_password_policy=0;                             # mysql 5.7 操作
## mysql>  ALTER USER 'root'@'localhost' IDENTIFIED BY 'gz_bigdatashow';     # mysql 5.7 操作
```

# 卸载mysql Yum Repository，防止更新
```
># yum -y remove mysql57-community-release-el7-10.noarch
将密码修改为”root”
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
```

# 权限赋予
## 对IP授予访问的权限
```
>$ sudo mysql -uroot -p123456
mysql>  GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost'     identified by '123456' with grant option;      
mysql>  GRANT ALL PRIVILEGES ON *.* TO 'root'@'127.0.0.1'     identified by '123456' with grant option;     
mysql>  GRANT ALL PRIVILEGES ON *.* TO 'root'@'192.168.1.193' identified by '123456' with grant option; 
mysql>  FLUSH PRIVILEGES;     
```  

# 设置开机启动
```
>$ sudo chkconfig mysqld on                #适配centos 6.X
##>$ sudo systemctl enable mysqld          #适配centos 7.X
##>$ sudo systemctl daemon-reload          #适配centos 7.X
```

# Mysql大小写敏感问题
https://blog.csdn.net/fdipzone/article/details/73692929
