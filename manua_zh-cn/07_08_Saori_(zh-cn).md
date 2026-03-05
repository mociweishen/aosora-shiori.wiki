# Saori

可以加载SAORI-universal( DLL 形式的)SAORI。 不支持 SAORI-basic（EXE 形式）。不过，使用代理 DLL（Proxy DLL）或许可以使其运行。

## Saori.Load() 

加载一个 SAORI。 返回的对象可以通过其 Request() 方法来调用 SAORI 功能。

Request 的返回值是关联数组，`Result`字段中包含执行结果。如果返回错误，则 在`Error`字段中包含错误内容。如果在加载时返回错误，则会抛出运行时错误。

```
// 一个调用 "Satori as SAORI" 的例子
local saori = Saori.Load("satori.dll");
function OnSaoriTest {
  return saori.Request("OnSaoriTest").Result;
}

```