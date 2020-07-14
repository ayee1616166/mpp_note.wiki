# 前提
```
将包放在某个指定的用户下
```

# CONFIGURE
```
># ./configure --prefix=/home/postgres/pgsqlX
```

# MAKE
```
># make
```

# MAKE INSTALL
```
># make install
```


# 添加用户，设置目录权限  
```
># adduser postgres
># passwd  postgres
># mkdir -p /home/postgres/data  
># chown -R postgres:postgres /home/postgres/data
```

# 设置环境变量  
```
># su - postgres
>$ vi ~/.bash_profile  
export PATH=/home/postgres/pgsqlX/bin:$PATH 
export PGDATABASE=dz_testdb
export PGPORT=7777
export PGDATA=/home/postgres/data
  
>$ source ~/.bash_profile  
```
  
# 初始化  
```
>$ initdb -D /home/postgres/data
```

# 启动数据库
```
>$ postgres -D /home/postgres/data >pgsql.log 2>&1 &
```

# 允许所有连接  
```
>$ vi /home/postgres/data/pg_hba.conf  
host all  all   0.0.0.0/0  trust  
:x
```

# 侦听所有连接  
```
> vi /home/postgres/data/postgresql.conf   
listen_addresses = '*'  
logging_collector = on
port=7777
:x  
```

# 重新加载配置
```
>$ pg_ctl reload -D /home/postgres/data
>$ createdb dz_testdb
>$ psql dz_testdb
```

# 其他维护指令
```
>$ pg_ctl start
>$ pg_ctl status
>$ pg_ctl stop
```

