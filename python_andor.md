## and & or

对python而言

> * 其一, 在不加括号时候, and优先级大于or
> * 其二, x or y 的值只可能是x或y.  x为真就是x, x为假就是y
> * 第三, x and y 的值只可能是x或y.  x为真就是y, x为假就是x

经典用法:
bool and x or y

```
>>> a='first'
>>> b='second'
>>> 1 and a or b
'first'
>>> (1 and a) or b
'first'
>>> 0 and a or b
'second'
>>> (0 and a) or b
'second'
>>>
```
这个语法看起来类似于 C 语言中的 bool ? a : b 表达式。整个表达式从左到右进行演算，所以先进行 and 表达式的演算。 1 and 'first' 演算值为 'first'，然后 'first' or 'second' 的演算值为 'first'。
0 and 'first' 演算值为 False，然后 0 or 'second' 演算值为 'second'。
and-or主要是用来模仿 三目运算符 bool?a:b的，即当表达式bool为真，则取a否则取b。