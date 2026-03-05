# Save
这是存档数据的对象。将任意内容写入 Save.Data 即可保存。存档数据会保存在 savedata.asv 中。这个文件最好不要包含在网络更新中。

在读取存档数据之前，会先触发一个名为 `OnAosoraDefaultSaveData` 的内部事件，触发时将默认存档数据写入 `Save.Data`，之后再读取存档数据，存档数据会覆盖默认数据。

目前，由于 `Save` 是在苍空中唯一管理保存信息的对象，所以不由基础程序保存的信息应在这里进行保存。
```
function OnAosoraDefaultSaveData {
  Save.Data.UserName = "哥哥";
}
 
talk OnBoot {
  早上好！ {Save.Data.UserName}！
}
```
可以保存数值、true、false、null、字符串、关联数组和线性数组，但其他对象（函数和内置对象）无法保存，即使在保存时存放在Save.Data中也会被忽略。
