# Shiori
这是用于访问 SHIORI Event 的 Reference 信息的对象。
一个典型的用法是，通过 `Shiori.Reference[0]` 可以获取事件的 Reference0。

## Shiori.Reference
SHIORI Event的 Reference 值以线性数组的形式存储。
```
local r = Shiori.Reference[0];
```

## Shiori.Headers
SHIORI Event的通用头信息以关联数组的形式储存。

## Shiori.SaoriValues
存储了线性数组。
当苍空作为 SAORI 使用时，会将内容作为 Values 返回给调用方的 SHIORI。

## Shiori.ResponseReference
存储着线性数组。
在这里设置任意元素，就可以在 SHIORI Event的响应（Response）中返回自定义的 Reference 值。

根据人格间通信的规范，在 `Reference0` 中设置目标人格的名称，就可以与同时启动的其他人格进行对话。 

由于线性数组最初是空的，因此在首次写入时，不该使用 
```
Shiori.ResponseReference[0] = "ghost";
```
而是要用
```
Shiori.ResponseReference.Add("ghost");
```

## 状态信息
以SHIORI Event的`Status`头中存在的状态作为键，存储布尔值 true 表示该状态激活。
例如，判断是否在对话中时，可以如下使用：
```
if(Shiori.talking){
    //处理
}
```