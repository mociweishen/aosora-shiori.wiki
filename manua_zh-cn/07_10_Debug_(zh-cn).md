# Debug

可以使用与调试相关的功能。  
如果不在项目文件（ghost.asproj, debug.asproj）中启用调试设置，有些功能可能无法使用。  

根据编程语言的不同，在非调试模式下，这些功能中输入的参数表达式可能不会被求值，但在苍空中，即使调试功能被禁用，也会对参数进行求值。

## Debug.isEnabled
如果启用了调试模式则返回 true，否则返回 false。
此调试模式表示 asproj 设置已启用或从 VSCode 启动调试，与基础软件的 SHIORI 调试模式无关。

## Debug.WriteLine()
将调试日志输出。 如果连接了 VSCode 调试器，则日志将输出到 VSCode。 
如果在 asproj 中启用了日志文件，也会输出到该日志文件。
```
Debug.WriteLine("log...");
```

## Debug.Assert()
仅在调试模式或连接到VSCode时处理“断言”。

如果第一个参数被评估为false或参数为空，则引发一个错误，该错误会忽略try块，并强制显示错误。

这是一种在编程中使用的技术，通过设置一个在正常情况下应该为真的条件，如果该条件不成立，则立即引发错误，从而帮助调试问题。

第二个参数可以设置错误的描述。可以省略。

```
local test = Test();    //true 期望返回true的处理
Debug.Assert(test, "有什么地方错了");
```