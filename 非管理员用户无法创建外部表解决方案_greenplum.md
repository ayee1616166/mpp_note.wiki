[toc]
# 1.修改master的配置文件,添加下面的内容:
```
gp_external_enable_exec = on       # enable external tables with EXECUTE.
gp_external_grant_privileges = on  # enable create http/gpfdist for non su's
```

# 2.重启GPDB集群即可


# 3.用非管理员用户验证

# 参考
```
http://blog.csdn.net/longzilong216/article/details/6448781

http://blog.itpub.net/7220098/viewspace-1135375/
```