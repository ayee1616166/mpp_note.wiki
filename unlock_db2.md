[toc]

# 参考
http://blog.csdn.net/rooklyn21/article/details/77936596

# 1.查询锁情况
```
# 把查询结果输出到lock.txt文件里,其中agent_id为哪个DB2进程锁了表
db2 "export to lock.txt of del select * from sysibmadm.locks_held with ur"
```

# 2.拿到上述的agent_id xxx，查询具体锁表的IP和应用程序
```
db2 list application | grep xxx
```

# 3.杀掉这个进程
```
db2 " force application(xxx)"
```

