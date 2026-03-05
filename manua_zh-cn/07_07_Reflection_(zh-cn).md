# Reflection

它提供了一套简单的反射机制。在苍空中，变量名等符号名和函数名是明确不同的东西，因此无法像里々那样将事件的引用和字符串连接起来跳转到诸如「Headつつかれ」这样的函数。但是，通过使用Reflection，就可以基于字符串来获取数据，从而实现类似的功能。
```
local a = 0;

//获取相同信息
local b = a;
local c = Reflection.Get("a");

//设置相同的值
a = 20;
Reflection.Set("a", 20);

//像里々那样使用
local col = "Head";
local func = Reflection.Get( col + "つつかれ");
return func();
```

## Reflection.Get()
通过变量名获取变量。

## Reflection.Set() 
通过变量名为变量设置值。