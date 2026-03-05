# 如何接收SHIORI Event
虽然以前已经多次介绍过，但这里再次明确说明如何响应 SHIORI Event。

当 SHIORI Event发生时，将调用作为单元变量存在的同名对话或函数，并且不带参数。

如果被调用的函数返回字符串，那么这个字符串将直接作为结果使用。如果返回的是函数，则会进一步以无参数的方式调用该函数，并使用其结果。如果返回其他类型，则将其转换为字符串后使用。

最终，如果字符串为空，则向基础软件返回 204 No Content；如果有内容，则返回 200 OK。

但是，包含句点 `.` 的事件会将句点转换为 `@` 来调用。因为苍空将句点用作运算符，所以无法在函数名等中使用，这是应对这种情况的措施。`@` 可以用于名称中。

例: `OnUpdate.OnDownloadBegin` -> `OnUpdate@OnDownloadBegin`
```
// 就像这样
function OnUpdate@OnDownloadBegin {
    return "\0talk";
}
```