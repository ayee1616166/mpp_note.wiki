- [求最大值](#求最大值)
- [剔除不需要的字符](#剔除不需要的字符)
- [返回数组](#返回数组)
- [python中字符串变数组返回](#python中字符串变数组返回)
- [传参-组合类型](#传参-组合类型)
- [自定义类型的返回值](#自定义类型的返回值)

# 求最大值
```
CREATE OR REPLACE FUNCTION pymax (a integer, b integer)
RETURNS integer
AS $$
    if (a is None) or (b is None):
        return None
    if a > b:
        return a
    return b
$$ LANGUAGE plpythonu;


select pymax(1,null);
select pymax(null,2);
select pymax(3,2);
```

# 剔除不需要的字符
```
# no.1
CREATE FUNCTION pystrip(x text)
RETURNS text
AS $$
    global x
    x = x.strip() # 现在好了
    return x
$$ LANGUAGE plpythonu;

# no.2
CREATE OR REPLACE FUNCTION pystrip(x text)
RETURNS text
AS $$
    global x
    x = x.strip('被剔除的字符') # 现在好了
    return x
$$ LANGUAGE plpythonu;
```

# 返回数组
```
CREATE FUNCTION return_arr()
RETURNS int[]
AS $$
    return (1, 2, 3, 4, 5)
$$ LANGUAGE plpythonu;


select return_arr();
```

# python中字符串变数组返回
```
注意在 Python 中，串是序列，这可能产生与 Python 程序员所熟悉的不同的效果：

CREATE FUNCTION return_str_arr()
RETURNS varchar[]
AS $$
    return "hello"
$$ LANGUAGE plpythonu;

SELECT return_str_arr();
```

# 传参-组合类型
```
CREATE TABLE employee (
name text,
salary integer,
age integer
);


CREATE FUNCTION overpaid (e employee)
RETURNS boolean
AS $$
    if e["salary"] > 200000:
        return True
    if (e["age"] < 30) and (e["salary"] > 100000):
        return True
    return False
$$ LANGUAGE plpythonu;

select overpaid(('qwer',1000000000,6)::employee);

```

# 自定义类型的返回值
```
CREATE TYPE named_value AS (
name text,
value integer
);

# no.1
#序列类型（一个元组或者列表，但不是集合，因为 集合不能被索引）
#被返回的序列对象必须具有和组合结果类型的域个数相同的项。索引号为 0 的项被分配
#给组合类型的第一个域，为 1 的项给第二个域，以此类推。例如： 

CREATE FUNCTION make_pair (name text, value integer)
RETURNS named_value
AS $$
    return [ name, value ]
    # or alternatively, as tuple: return ( name, value )
$$ LANGUAGE plpythonu;


select make_pair('qq',6);

# no.2
#要为任意列返回一个 SQL 空，应在对应的位置插入None。
#映射（字典）
#用列名作为键从映射中检索每一个结果类型列的值。例如：

CREATE OR REPLACE FUNCTION make_pair (name text, value integer)
RETURNS named_value
AS $$
    return { "name": name, "value": value }
$$ LANGUAGE plpythonu;

select make_pair('asdf',123456);

# no.3
#任何额外的字典键/值对都会被忽略。丢失的键会被当做错误。要为任意列返回一个
#SQL 空，应用相应的列名作为键插入None。
#对象（任何提供方法__getattr__的对象）
#这和映射的运作方式相同。例如：

CREATE OR REPLACE FUNCTION make_pair (name text, value integer)
RETURNS named_value
AS $$
    class named_value:
        def __init__ (self, n, v):
        	self.name = n
        	self.value = v
        
    return named_value(name, value)
    

$$ LANGUAGE plpythonu;

--select make_pair('aa',123456);
--select make_pair(null,999999);
--select make_pair(null,null);


CREATE OR REPLACE FUNCTION make_pair (name text, value integer)
RETURNS named_value
AS $$
    # 或简单地
    class nv: pass
    nv.name = name
    nv.value = value
    return nv
$$ LANGUAGE plpythonu;

--select make_pair('aa',123456);
--select make_pair(null,999999);
--select make_pair(null,null);


# no.4
也支持具有OUT参数的函数。例如：

CREATE FUNCTION multiout_simple(OUT i integer, OUT j integer) AS $$
    return (1, 2)
$$ LANGUAGE plpythonu;
SELECT * FROM multiout_simple();
```