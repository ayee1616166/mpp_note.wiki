[toc]

# 1.安装包下载
```
db2exc_970_LNX_x86_64.tar.gz   ## 最新版先决条件难以解决~~
```

# 2.解压
```
># cd /opt/soft
># tar zxvf db2exc_970_LNX_x86_64.tar.gz
```

# 3.检查是否缺少依赖包
```
># cd expc 
># ./db2prereqcheck  
WARNING:
   The 32 bit library file libstdc++.so.6 is not found on the system. 
   32-bit applications may be affected.
```
 
# 4.安装缺少的依赖包
```
># yum install libstdc++6
># yum whatprovides libstdc++.so.6    /*查找libstdc++.so.6是通过哪个安装包来提供的*/
```

 
# 5.安装
```
># ./db2_install
用于安装产品的缺省目录 － /opt/ibm/db2/V9.7

***********************************************************
要选择另一个目录用于安装吗？[是/否]
是
输入安装目录的完整路径名 －

------------------------------------------------
/opt/ibm/db2/V9.7
正在初始化 DB2 安装。

 要执行的任务总数为：36 
要执行的所有任务的总估计时间为：1302 

任务 #1 启动
描述：正在检查许可协议的接受情况 
估计时间 1 秒 
任务 #1 结束 
......
任务 #36 启动
描述：正在更新全局概要文件注册表 
估计时间 3 秒 
任务 #36 结束 

已成功完成执行。

有关更多信息，请参阅 "/tmp/db2_install.log.12749" 上的 DB2
安装日志。
```

# 6.注册 
```
># cd /opt/soft/expc/db2/license/
># /opt/ibm/db2/V9.7/adm/db2licm  -a db2expc_uw.lic 

LIC1402I  License added successfully.
LIC1426I  This product is now licensed for use as outlined in your License Agreement.  USE OF THE PRODUCT CONSTITUTES ACCEPTANCE OF THE TERMS OF THE IBM LICENSE AGREEMENT, LOCATED IN THE FOLLOWING DIRECTORY: "/opt/ibm/db2/V9.7/license/zh_CN.utf8"
```

# 7.创建三个用户组
```
># groupadd -g 901 db2iadm1
># groupadd -g 902 db2fadm1
># groupadd -g 903 db2dadm1
```

# 8.创建三个用户(分别是拥有实例的用户,受防护的用户,DAS用户)且指定对应的用户组
```
># useradd -g db2iadm1 -u 101 -d  /home/db2inst1 -m  db2inst1
># useradd -g db2fadm1 -u 102 -d  /home/db2fenc1 -m  db2fenc1
># useradd -g db2dadm1 -u 103 -d  /home/db2dasusr1 -m  db2dasusr1
```
 
# 9.添加三个用户的密码(添加实例的用户密码)
```
># echo "db2inst1"   | passwd db2inst1      --stdin
># echo "db2fenc1"   | passwd db2fenc1      --stdin
># echo "db2dasusr1" | passwd db2dasusr1    --stdin
```

# 10.检查用户组和用户是否创建成功
```
># more /etc/group | grep db2
># more /etc/passwd | grep db2
```

# 11.创建实例
```
># cd /opt/ibm/db2/V9.7/instance
># ./dascrt  -u db2dasusr1            (注:创建DB2管理服务器)
SQL1092N  "db2dasusr1" does not have the authority to perform the requested command or operation.
DBI1070I  Program dascrt completed successfully.

># ./db2icrt -u db2fenc1   db2inst1   (注:创建DB2实例)
DBI1070I  Program db2icrt completed successfully.

第二种方法
[
或者[root@localhost instance]# ./db2icrt -a server -u db2fenc1 db2inst1 (注:创建DB2实例)
这里dascrt创建的是DB2 adminstration server,每台服务器只有一个这种server,为进行DB2管理(比如运行控制中心)所必须,同时指定其管理用户是db2dasusr1 ,db2icrt创建的是实例,其名字一般和管理用户名一样,这里db2fenc1指定db2inst1为它的防护用户,而db2inst1为一实例用户
]
```

# 12.配置DB2
```
1)设置DB2自启动(注:依然在root用户下)
># pwd
/opt/ibm/db2/V9.7/instance
># ./db2iauto -on db2inst1
--设置对db2inst1在Linux启动时自动启动。

2)修改网络服务端口(注:在db2inst1用户下)修改DB2的服务端口为50658,默认情况下端口是50000
># su - db2inst1
>$ db2 update dbm cfg using SVCENAME 50658
DB20000I  The UPDATE DATABASE MANAGER CONFIGURATION command completed 
successfully.

3)修改DB2连接方式为TCP/IP
>$ db2set DB2COMM=TCPIP
修改DB2连接方式为TCPIP,然后可通过JDBC、ODBC等访问本DB2服务器上的数据库,安装了DB2客户端的其它机器也可访问数据库。
```

# 13.查看DB2许可证情况
```
># su - db2inst1
>$ db2licm -l
Product name:                     "DB2 Express-C"
License type:                     "Unwarranted"
Expiry date:                      "Permanent"
Product identifier:               "db2expc"
Version information:              "9.7"
Max number of CPUs:               "2"
Max amount of memory (GB):        "2"
注:上面为官网下载的免费DB2版本

/********************************************************************************
>$ db2licm -l
Product Name                            = "DB2 Universal Database Express Edition"
Product Identifier                      = "DB2EXP"
Version Information                     = "8.2"
Expiry Date                             = "Permanent"
Registered User Policy                  = "Disabled"
Enforcement Policy                      = "Soft Stop"
Number of processors                    = "1"
Number of licensed processors           = "2"
Annotation                              = ""
Other information                       = ""
注:上面为商业使用中的付费DB2版本
********************************************************************************/
```

# 14.查看DB2版本
```
># su - db2inst1
>$ db2level 
DB21085I  Instance "db2inst1" uses "64" bits and DB2 code release "SQL09070" 
with level identifier "08010107".
Informational tokens are "DB2 v9.7.0.0", "s090521", "LINUXAMD6497", and Fix 
Pack "0".
Product is installed at "/opt/ibm/db2/V9.7".
```
 

# 参考:
```
安装教程
http://blog.csdn.net/sunrier/article/details/7826233
```