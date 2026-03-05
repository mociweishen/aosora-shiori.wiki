# unit.std.File
这是访问文件系统的功能。
从安全角度来看，如果SecurityLevel(安全级别)不是Local(本地)的SHIORI请求都会失败。
请在路径中输入非空字符串，否则会抛出异常。

```
local str1 = File.ReadAllText("test.txt");
local str2 = File.ReadAllText("test.txt", "Shift_JIS");
```
`File.ReadAllText()` 用于读取文本文件的内容，并将其作为字符串返回。如果操作失败，则返回 `null`。
如果读取的文件不是 `UTF-8` 编码，则需要指定字符编码（目前仅支持 `Shift_JIS`）。

```
File.WriteAllText("test.txt", "てすと");
File.WriteAllText("test.txt", "てすと", "Shift_JIS");
```
`File.WriteAllText()` 是用于写入文本文件的函数。返回值表示操作成功（true）或失败（false）。
请注意，同名文件将被覆盖。
如果希望以 `Shift_JIS` 编码写入，需要指定字符编码。

```
File.Move("test.txt", "test2.txt");
File.Copy("test.txt", "test2.txt");
```
`File.Move()` 和 `File.Copy()` 是用于移动/重命名或复制文件的函数。参数顺序为源文件路径、目标文件路径。返回值表示操作成功（true）或失败（false）。
请注意，目标文件会被覆盖。

```
File.Exists("test.txt");  // 是否存在
File.IsFile("test.txt");  // 是否是文件
File.IsDirectory("test.txt"); // 是否是文件夹
```
这些函数用于检查指定路径是否存在、是否为文件或文件夹，返回值均为 `true`/`false`。

```
File.CreateDirectory("test/test");
```
`File.CreateDirectory()` 用于创建文件夹。返回值表示操作成功（true）或失败（false）。
如果指定的文件夹的父文件夹不存在，则会自动创建父文件夹。
