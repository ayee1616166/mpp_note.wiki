[toc]


# 参考
```
https://www.opsdash.com/blog/postgres-getting-started-patroni.html
https://www.postgresql.org/docs/10/static/runtime-config-replication.html
```

# 必须组件安装
```
># yum install openssl -y
># yum install openssl-devel -y
```

# 升级python

# 查看系统信息
```
># cat /etc/redhat-release
CentOS release 6.8 (Final)
># uname -r
2.6.32-358.el6.x86_64
```

# 查看已安装python版本
```
># python -V
Python 2.6.6
```

# 下载编译安装python2.7.9版本源码包
```
># wget https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tgz
># tar xvf Python-2.7.9.tgz
># cd Python-2.7.9
># ./configure
># make all
># make install
># make clean
># make distclean
```

# 此时没有覆盖老版本，再将原来/usr/bin/python链接改为别的名字
```
># mv /usr/bin/python /usr/bin/python_old2
★再建立新版本python的链接
># ln -s /usr/local/bin/python /usr/bin/python
```

# 检查升级后的python版本
```
># python -V
Python 2.7.9
```

# 安装剩余插件  
```
>#cd /home/pg10/soft
>#sh tools_list.sh
注意:其中PyYAML-3.13.tar.gz和psycopg2-2.7.5.tar.gz  需要手动安装 
```
  
# 创建数据目录
```
>$ su - pg10
>$ mkdir /home/pg10/data/standby01
>$ mkdir /home/pg10/data/standby02
>$ mkdir /home/pg10/data/standby03
>$ mkdir /home/pg10/data/standby04
>$ mkdir /home/pg10/data/standby05
>$ mkdir /home/pg10/data/standby06
>$ chmod 700 /home/pg10/data/standby*
```

# 环境变量配置
```
>$ su - pg10
>$ vi ~/.bashrc
export PATH=/home/pg10/pgsql/bin:$PATH
export LD_LIBRARY_PATH=/home/pg10/pgsql/lib:$LD_LIBRARY_PATH 
```

# etcd启动
```
>$cd /home/pg10/soft
>$sh etcd_start
>$tail -f etcd.log
```

# 配置yml文件
```
>$cd /home/pg10/soft/patroni_work
>$ ls  #具体配置参考模板
pg-1.yml  pg-2.yml  pg-3.yml  pg-4.yml  pg-5.yml  pg-6.yml
```

# 启动所有postgres
```
>$vi patroni_master_start
nohup patroni patroni_work/pg-1.yml >pg-1.log 2>&1 &
nohup patroni patroni_work/pg-2.yml >pg-2.log 2>&1 &
nohup patroni patroni_work/pg-3.yml >pg-3.log 2>&1 &
nohup patroni patroni_work/pg-4.yml >pg-4.log 2>&1 &
nohup patroni patroni_work/pg-5.yml >pg-5.log 2>&1 &
nohup patroni patroni_work/pg-6.yml >pg-6.log 2>&1 &

>$ sh patroni_master_start 
>$ tail -f pg-1.log
>$ patronictl -d etcd://127.0.0.1:2379 list my-ha-cluster

>$vi patroni_standby_start
nohup patroni patroni_work/pg-2.yml >pg-2.log 2>&1 &
nohup patroni patroni_work/pg-3.yml >pg-3.log 2>&1 &
nohup patroni patroni_work/pg-4.yml >pg-4.log 2>&1 &
nohup patroni patroni_work/pg-5.yml >pg-5.log 2>&1 &
nohup patroni patroni_work/pg-6.yml >pg-6.log 2>&1 &

>$ sh patroni_standby_start
>$ tail -f pg-X.log
```


# 查看状态
```
>$ patronictl -d etcd://127.0.0.1:2379 list my-ha-cluster
```

# 切换leader
```
>$  patronictl -d etcd://127.0.0.1:2379 failover  my-ha-cluster
Candidate ['pg-2', 'pg-3', 'pg-4', 'pg-5', 'pg-6'] []: pg-5
Current cluster topology
+---------------+--------+--------+--------+---------+-----------+
|    Cluster    | Member |  Host  |  Role  |  State  | Lag in MB |
+---------------+--------+--------+--------+---------+-----------+
| my-ha-cluster |  pg-1  | pg10ha | Leader | running |       0.0 |
| my-ha-cluster |  pg-2  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-3  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-4  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-5  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-6  | pg10ha |        | running |       0.0 |
+---------------+--------+--------+--------+---------+-----------+
Are you sure you want to failover cluster my-ha-cluster, demoting current master pg-1? [y/N]: y
2018-07-10 16:51:37.15337 Successfully failed over to "pg-5"
+---------------+--------+--------+--------+---------+-----------+
|    Cluster    | Member |  Host  |  Role  |  State  | Lag in MB |
+---------------+--------+--------+--------+---------+-----------+
| my-ha-cluster |  pg-1  | pg10ha |        | stopped |   unknown |
| my-ha-cluster |  pg-2  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-3  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-4  | pg10ha |        | running |       0.0 |
| my-ha-cluster |  pg-5  | pg10ha | Leader | running |           |
| my-ha-cluster |  pg-6  | pg10ha |        | running |       0.0 |
+---------------+--------+--------+--------+---------+-----------+
```

# 查看状态
```
>$ patronictl -d etcd://127.0.0.1:2379 list my-ha-cluster
```

