## "+" 是怎么连接字符串的？（JDK1.7及以上）

**总结：**
* 使用 "+" 连接字符串时，实际上是使用临时创建的StringBuilder对象来辅助完成的。
* 对于编译时常量，在编译后直接计算出字符串的值，而不会在运行时创建临时的StringBuilder对象来完成字符串连接。
* 在循环中对String对象进行连接，应该直接使用## ## StringBuilder代替 "+"，这样可以提高性能。

**注意：**
当使用运算符 "+" 连接字符串时，如果两个操作数都是编译时常量，则在编译时期就会计算该字符串的值，而不会在运行时创建StringBuilder对象。

```
final String s = "abc";
String x = "abc" + "def"; // 两个操作数都是常量，运行时不会创建StringBuilder对象
String y = s + "def"; // s和"def"都是编译时常量，不会创建StringBuilder对象，实际上x和y指向同一个对象，即"abcdef"
String z = y + "abc"; // y是变量，则在运行时会创建StringBuilder对象
```

## 不可修改的String对象
