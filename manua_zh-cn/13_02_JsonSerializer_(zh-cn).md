# unit.std.JsonSerializer
将苍空的数据与 JSON 字符串互相转换。
由于使用了与存档数据相同的机制，因此是否能转换或恢复，与存档数据遵循相同的规则。

```
local str = JsonSerializer.Serialize(obj);
```
`JsonSerializer.Serialize()`会将苍空的数据转换为 JSON 字符串。
类似于 JavaScript 的 `JSON.stringify()`。

```
local obj = JsonSerializer.Deserialize(str);
```
`JsonSerializer.Deserialize()` 会将 JSON 字符串转换为苍空的数据。若失败，则返回 `null`。
类似于 JavaScript 的 `JSON.parse()`。