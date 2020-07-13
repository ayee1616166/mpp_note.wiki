[toc]

# pg_dump && pg_restore小数据量备份与恢复
```
导出方法:
	pg_dump  -F c -Z 9 testdb >testdb.pg_dump 2>input_testdb.err &
导入方法:
	pg_restore -d testdb -Fc  testdb.pg_dump 2>output_testdb.err &
```