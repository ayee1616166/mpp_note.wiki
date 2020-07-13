
- [求最大值](#求最大值)
- [返回数组](#返回数组)
- [根据数值返回字符串](#根据数值返回字符串)

# 求最大值
```
如果一个 SQL 空值被传给一个函数，在 Perl 中该参数值将呈现为“undefined”。
上述函数定义对于 空输入的行为不太好（实际上，它会把它们当作零）。
我们可以为函数 定义增加STRICT让PostgreSQL 干得更合理：
如果空值被传入，函数将根本不会被调用，而只是自动 返回一个空结果。
另外一种方式，我们可以在函数体中检查未定义的 输入。例如，
假设我们想让带有一个空参数或者一个非空参数的 perl_max返回非空参数而不是空值：

CREATE OR REPLACE FUNCTION perl_max (integer, integer) 
RETURNS integer 
AS $$
	my ($x, $y) = @_;
	if (not defined $x) 
	{
		return undef if not defined $y;
		return $y;
	}

	return $x if not defined $y;
	return $x if $x > $y;
	return $y;
$$ LANGUAGE plperl; 
```

# 返回数组
```
如上所述，要从一个 PL/Perl 函数返回一个 SQL 空值，就返回一个未定义值。 
不管函数是严格的还是非严格的都可以这样做。
一个非引用的函数参数中的任何东西都是一个串，
是相关数据类型的标准 PostgreSQL外部文本表达。
在普通 数字或文本类型的情况下，Perl 将会做正确的事情并且程序员通常不需要 操
心。不过，在其他情况下将需要被转换成在 Perl 中更可用的形式。例如， decode_bytea函
数可以被用来把类型 bytea的参数转换成未转义的二进制形式。
类似地，回传给PostgreSQL的值必须 是外部文本表达格式。例如，encode_bytea 函数可以
被用来转义二进制数据得到类型bytea的返回值。
Perl 可以把PostgreSQL数组返回为对 Perl 数组的引用。这里有一个例子：

CREATE OR REPLACE function returns_array()
RETURNS text[][] AS $$
return [['a"b','c,d'],['e\\f','g']];
$$ LANGUAGE plperl;
select returns_array(); 
```

# 根据数值返回字符串
```
Perl 把PostgreSQL数组作为被 bless 过的 PostgreSQL::InServer::ARRAY对象传递。
这个对象可以被当作 一个数组引用或者一个串，
允许为了向后兼容性与为 9.1 以下版本的PostgreSQL编写的 Perl 代码一起运行。 
例如：

CREATE OR REPLACE FUNCTION concat_array_elements(text[]) 
RETURNS TEXT 
AS $$
	my $arg = shift;
	my $result = "";
	return undef if (!defined $arg);
	# as an array reference
	for (@$arg) 
	{
		$result .= $_;
	}
	# also works as a string

	$result .= $arg;
	return $result;
$$ LANGUAGE plperl;

SELECT concat_array_elements(ARRAY['PL','/','Perl']);
```