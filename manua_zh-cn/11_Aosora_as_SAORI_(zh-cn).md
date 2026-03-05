# Aosora作为SAORI

可以将苍空作为SAORI加载。  

在这种情况下，请求的第一个参数作为SHIORI Event的ID传递给苍空，之后的参数作为SHIORI的`Reference`传递给苍空。注意，在苍空的使用中，如果第一个参数包含句点`.`，则调用时将转换为`@`标记。

返回值将函数的返回值作为SAORI的返回值。通过在线性代数`Shiori.SaoriValues`中写入数据，也可以返回值。

## 里々的情况

假设你已将`aosora.dll`以`aosora`的名字注册到了`satori_conf.txt`中，并通过`ghost.asproj`加载了`main.as`。
```dic_main.txt(里々)
：（１）哈喽、苍空！
（aosora,AosoraTest,里々）（Ｓ０）
 ```

```main.as(苍空)
function AosoraTest() {
  Shiori.SaoriValues = ["你好！"];
  return "\s[1]哈喽、{Shiori.Reference[0]}！";
}
```

## 错误处理

调用以下两个事件时，将由苍空方进行处理，并返回错误信息。

* HasLoadError
  * 在加载SAORI时，如果发生错误，将返回1，否则返回0。
  * 如果脚本解析错误或在启动事件中发生错误，将被视为启动失败，从而无法正常调用常规事件。

* GetLastError
  * 除`GetError`、`HasLoadError`外，返回最后一次调用时发生的错误信息。
  * 如果没有错误则返回0，有错误则返回错误数量。通常错误信息只有一个，但在脚本解析错误的情况下会返回多个。
  * 如果`GetLastError`不为0，且`HasLoadError`为 1，则为加载错误；如果 HasLoadError 为 0，则为运行时错误。

## 其他  
作者没有用过 SHIORI as SAORI，如果有错误的话请联系作者。