# TalkBuilder

控制对话块的返回值是如何组合的。

## TalkBuilder.Current.AutoLineBreak
在换行时插入的字符串。默认值为`"\n"`。
```
TalkBuilder.Current.AutoLineBreak = "\n";
```

## TalkBuilder.Current.ScopeChangeLineBreak
作为作用域切换时的换行符插入的字符串。
默认值为`"\n\n[half]"`。
```
TalkBuilder.Current.ScopeChangeLineBreak = "\n\n[half]";
```

## TalkBuilder.Current.Head
(试验性的) 指定talk块开头的内容。
这个行为是试验性的，可能会根据用户的意见而改变。

## 默认值
`TalkBuilder.Current` 的内容会在每次事件处理时重置为默认值。
通过 `TalkBuilder.Default.～` 修改相同的值，可以更改默认值。