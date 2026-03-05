# Random

随机选择功能。目前功能还很少，但后续会根据需要逐步增加。

## Random.Select()
从线性数组中随机取出一个。
```
local word = Random.Select(["呦", "嘿", "嗨"]);
```

## Random.CreateSelector()
创建一个选择器对象。
会返回一个可作为函数调用的对象，调用时会从传入的线性数组中随机返回一个元素。

通过此函数可获取的对象，与使用 `function Name {...}` 或 `talk Name {...}` 语法创建函数时所创建的对象相同，是使用避免重复的方式对内部对象进行抽签选取的。
* 注意：若将函数作为元素输入此功能，与使用 `function Name {...}` 语法创建时一样，在随机选择后会进行函数调用，并返回其结果。 →[[OverloadedFunctionList|07_11_OverloadedFunctionList_(zh-cn)]]

* 无参数调用时，会创建一个空的选择器对象。此方法适用于特殊用途。 
```
local selector = Random.CreateSelector(["呦", "嘿", "嗨"]);
local word = selector();
```
`Random.CreateSelector()`每次使用都会创建一个新的重复判定对象，所以每次随机选择`Random.CreateSelector()`不能很好地避免重复。可以作为单元变量或函数之外的局部变量来使用。

## Random.GetIndex()
在两个值之间获取一个大于等于0的随机整数。
也可以用于想要随机确定线性数组索引的情况。
```
local idx = Random.GetIndex(0, 10); // -> 获取 0 ~ 9 的随机整数
```

## Random.GetNumber()
通过实数获取随机数。
获取 `0.0` ~ `1.0` 之间的随机小数。
```
local n = Random.GetNumber(); // 获取 0.0 ~ 1.0 的随机数
```