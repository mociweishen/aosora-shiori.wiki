aosora 0.2 仍处于测试版阶段，暂独立于其他页面。
对应版本 0.2.5

即使不了解这些功能，也可以使用aosora。
这主要是为那些想在aosora中进行更像正规编程的人准备的，您只需在觉得有必要时阅读即可。

# 类
它提供了一种基本的面向对象语言的类功能。
对于接触过这类语言的人来说或许容易理解，但其功能却稍显复杂。 
简单来说，类就是将关联数组与函数结合起来的一种结构，可以将处理过程与数据捆绑在一起。
```
class MyClass {
  init {
    this.count = 0;
  }

  function AddCount {
    this.count += 1;
  }
}
```

首先，类的定义以关键字`class`开头，后接该类的名称，再用大括号括起来。
`init { }` 看起来很像函数，但它实际上是一种构造函数，会在使用`new`关键字创建类的实例时被调用。和函数一样，它也可以带有参数。如果不需要执行任何操作，可以不写这个初始化块；不过，在大多数情况下，它常用于设置类的初始状态（比如将数字初始化为零）。

此外，还可以编写函数和对话。
 
使用时，可像调用函数一样，通过`new MyClass()`这种方式使用new关键字来调用类名。此时会触发之前提到的init方法，因此如有需要，可以传入参数。这样一来，就创建了类的实例（对象），之后便可像访问关联数组一样，通过引用其中的内容来获取变量或调用函数。
```
function TestFunc {
  local obj = new MyClass();
  obj.AddCount();
  return obj.count;
}

```

## this关键词
频繁出现的this是一个关键词，表示当前类的实例（即对象本身）。

在下面的示例中，我们创建了两个MyClass()对象。它们各自拥有不同的内容。
我们在objA上使用了AddCount()方法，此时AddCount函数中的this将被赋值为objA。
```
local objA = new MyClass();
local objB = new MyClass();

objA.AddCount();
```

熟悉编程的朋友可能知道，某些语言允许省略this关键词。
Aosora是一种不能省略this关键词的语言。 
## 继承与重写
类可以通过继承进行扩展。
在定义类时，只需在类名后紧跟冒号并指定其父类，即可实现继承。继承后，可以添加或覆盖功能。

```
class MyClass2 : MyClass {
  function AddCount() {
    this.count += 10;
  }
}
```

MyClass2继承了MyClass，因此父类的构造函数会被自动执行，this.count 被初始化为 0。
但MyClass2中重新定义了AddCount()，这就会重写父类的方法。调用时，执行的是子类版本（每次加 10），而不是父类的版本（每次加 1）。

函数会被覆盖，但构造函数不会被覆盖，实例化时，会先调用父类的构造函数，再调用子类的构造函数。
如果父类的构造函数需要参数，可以在子类的init后面使用 `: base(...)`来调用父类的构造函数，并传入参数。
如果不写 `: base(...)` 或者省略子类的构造函数，那么父类的构造函数会被调用，但不会传递任何参数。
```
class MyClass3 : OtherClass{
  init(arg) : base(arg) {
    this.count = 5;
  }
}
```

## 使用类的注意事项
类的实例不能保存在存档数据中。使用时需要注意这一点。 


# 单元(unit)
单元相当于其他编程语言中的命名空间或包的功能。aosora 没有包管理这类概念，又因为是动态语言，称其为命名空间也有些不太贴切，因此我独立定义了 `unit`这个关键字。 

在“里々”中，所有辞书的单词和句子都是同等对待的，所以借用他人辞书来制作内容时，必须逐一确认自己的辞书与对方的辞书是否存在名称冲突。
aosora 可以为每个文件指定“单元”来进行大分类，因此如果要编写可供他人借用的代码，只要起一个自己原创的“单元”名，就能最大程度地避免函数名等与他人的冲突

```
unit myunit;

function MyFunc {
  return "Hello";
}
```

在`unit`关键字后写上单元名，再加分号即可指定单元名。
一个文件中只能指定一次单元，且必须写在文件的最外层。

按照上述方式书写，`MyFunc`函数就表示为“myunit单元中的MyFunc函数”。
接下来，我们来准备一个单独的文件。

```
talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

这次另一个文件里也有一个同名的 MyFunc 函数。
不过，从 OnMouseDoubleClick 调用的会是本文件中的 MyFunc 函数。
因为“myunit 单元中的 MyFunc 函数”位于 myunit 这个单元（分区）之中，所以与这里的 MyFunc 明确区分开来。

若要调用 myunit 中的 MyFunc，可以这样写：

```
talk OnMouseDoubleClick {
  \s[0]{unit.myunit.MyFunc()}
}
```

`unit.myunit` 表示 myunit 这个单元，然后调用其中的 MyFunc。
正是由于必须通过 unit 关键字才能接触“其他单元的内容”，从而降低了名称冲突的风险。

## 隐式main单元
上述代码，以及 aosora 0.1 时代的代码都没有指定单元。
这种情况下，它们会被自动放入 main 单元。也就是说，前面的代码实际上等同于以下写法：

```
unit main; // 不写也可以

talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

这里也同样可以通过 unit.main.MyFunc() 调用 MyFunc（在 main 单元之外就必须使用这种调用方式）。

main 单元有两个重要特征，如果你会使用单元，请务必记住：
* 未指定单元名的脚本会被放入 main 单元。
* SHIORI 事件会调用 main 单元中的函数或对话。

第二个特征也很重要。假如你借给别人的代码需要接收 SHIORI 事件，而借用方的 Ghost 也使用了同样的 SHIORI 事件，就会造成困扰。
为了避免这种情况，规定 main 单元以外的单元无法接收 SHIORI 事件。

话虽如此，像使用 `\q[]` 标签这种需要接收 SHIORI 事件的情况还是会很棘手……这时可以将其展开到 main 单元中。
```
unit myunit;
function OnMouseDoubleClick {
 //做点什么
}

//写入main单元的变量
unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
```

通过这种方式，我们可以将另一个单元的任意变量写入 main单元的`OnMouseDoubleClick`。这样的话，如果是自己的事件名称的话可能没有问题，但是像`OnMouseDoubleClick`这样经常使用的事件被随意替换的话可能会让使用者感到困扰。

如下面所示，如果只有在调用 Setup函数时才覆盖 main单元，使用方就可以自己控制是否覆盖，这可能会比较好。此外，在这种情况下，如果使用方不希望覆盖，也可以选择在适当的时机单独调用 `unit.myunit.OnMouseDoubleClick`。
```
unit myunit;

function OnMouseDoubleClick {
 //做点什么
}

function Setup {
  //写入main单元变量
  unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
}
```

最后，请避免在自定义的单元名称中使用 `system` 和 `std`。因为这些名称用于苍空方面的功能，所以最好避免与它们冲突。

## use 省略指定单元名称
为了调用其他单元的功能每次都写`unit.myunit. ~`有点麻烦，所以有可以省略的方法。
在 `use` 后输入单位名称，可以省略`unit`关键字，直接从`myunit`访问。
```
use myunit;

myunit.Setup();
```

在 `use` 中，除了可以指定“单元”，还可以指定“单元内的某个东西”，所以如果指定 `myunit.Setup`，就可以省略之前的 `unit.myunit` 来调用 `Setup`函数。
但是 `use` 的使用范围仅限于“单元内的某个东西”，不能指定“单元内关联数组的某个元素”等。
```
use myunit.Setup;

Setup();
```

使用星号就可以直接调用指定单元中的所有元素。
```
use myunit.*;

Setup();
```

省略的越多，描述的量就越少，但最好避免自己不太清楚调用哪个单元的功能。
集中在经常使用的东西上省略就好了。

其他注意的点
*use只能像指定unit一样，在文件的最外层使用。
  * `use` 会影响整个文件。
* 即使在 main 单元中写了 `use myunit.*;` 之类的，也并不意味着 myunit 单元的函数会被 SHIORI 事件直接调用。
  * 只是为了简化该文件中的描述。
* 在所有脚本中，都隐式地包含相当于 `use system.*;` 的指定。
  * 在 `Shiori.Reference[0]` 等中使用的 Shiori，严格来说属于 system单元，可以通过 `unit.system.Shiori` 调用，但这样可以像使用苍空0.1一样使用。
* 在所有脚本中，都隐式地包含相当于 `use (该文件的单元名).*` 的指定。
  * 这就是为什么不需要对自己的单位长篇大论地写成 `unit.～` 的原因。
* 如果因为 `use` 而导致与其他单元或函数的调用名冲突，优先使用先被 use 的那个。
  * 不论顺序，未使用星号的指定优先级高于使用星号的指定。
    * 这里的优先规则比较难理解，也有可能会进行重新审查，所以请尽量避免使用可能会出现名称重复的操作。
  * 虽然说会有相同的调用名称，但因为是从中选择一个来调用，所以不会变成“在整合后从中随机”的调用方式。

## 分层单元
单元可以通过句点进行层次化（一个单元中可以包含另一个单元）。

进行这种单元指定时，会变成“`myunit` 单元中的 `internal` 单元”这样的指定。在层级单元的脚本中，除了 `myunit.internal` 单元之外，父层级的 `myunit` 单元也会隐式地被设置为 `use`。
```
unit myunit.internal;
```
可能适合用于实现“对外接口”和“内部实现”的分离。

# 单元文件
即使使用单元将脚本作为独立功能进行整理，如果有多个单元，在使用时就需要在 `ghost.asproj` 中逐一声明，这很繁琐。
在这种情况下，可以使用单元文件来简化这一过程。

单元文件需使用 `.asunit` 扩展名创建，这样可以将原本写在 `ghost.asproj` 中的内容分离到其他文件中。
例如，创建一个名为 `file.asunit` 的文件，并按如下方式列举脚本。

```
file1.as
file2.as
file3.as
```

在 `ghost.asproj` 中使用 `unit` 来指定单元文件。
```
unit,file.asunit
```

通过这样做，写在 `file.asunit` 中的内容会被导入到 ghost.asproj` 中，因此在将 file 单元应用到其他 ghost 时，写入 asproj 的内容就会少很多。

* 在用 `unit,文件名` 指定的单元文件中，除了可以通过写入文件名来指定加载脚本外，还可以通过 `unit,文件名` 再指定另一个单元，但无法进行其他设置。
  * 这是为了保护单元文件，以免被 `asproj` 方面的特殊设置修改。
* 在单元文件中记载的文件路径，是相对于单元文件所在文件夹的相对路径。
  * 在给单元分类到文件夹时可能会很方便。
* 功能本身是指定文件的读取，所以与单元本身没有直接关系。
  * 将不同的单元合并到一个单元文件中，或者将 main单元写入单元文件也没有问题。
* 即使在整个过程中多次指定同一个脚本单元文件，也不会重复加载。

# 异常
异常是参考一般编程语言中存在的错误处理系统而设计的机制。
在苍空里，当幽灵启动后发生某些问题（不包括由于语法错误等导致的加载失败）时，系统会“抛出异常”，并在人格的气泡框中显示“运行时错误”。

通过正确进行异常处理，可以根据需要继续执行流程，避免向用户显示"运行时错误"，或者可以在脚本中主动抛出异常。

## 关于异常和错误的原则
苍空原则上是为了即使编程知识不丰富的人也能容易使用而制作的。
在“处理失败”的情况下，原则上不会抛出异常，而是通过返回值返回信息，例如函数会返回 `null`，或者通过返回值返回操作是否成功。
对于明显错误的参数内容或数量不足等“使用错误”，才会抛出异常。

这是为了尽可能在正确使用功能的前提下不触发异常，使得即使没有本节知识，也能编写一遍完整的脚本。

## 抛出异常

如果想从程序中主动抛出异常，在 `throw` 语句后写上异常对象。传递值的方式类似于 `return` 语句。不过在这里可以传递的只能是 `Error` 类及其继承类的实例。下面的例子中使用 `new` 创建了一个 `Error` 类。（关于类和 `new`，请参阅类的说明）
```
function Test {
  throw new Error();
}
```
这样做的话，在执行 `throw` 语句的时刻会中断处理并引发“运行时错误”。

也可以附带一些错误信息。
顺便说一下，下面是一个不好的例子。一般最好指出其中的问题。
```
throw new Error("エラーです！");
```

另外，异常是类，所以也可以通过继承来创建自定义的异常。Error 类的详细内容在文末的附加功能部分进行了总结。
```
class MyError : Error {
  init : base("出错了！") {
  }
}
```

## 处理异常
发出的异常可以通过适当处理，在不显示运行时错误的情况下秘密处理。
可以像下面这样使用 `try - catch` 语法。

`try` 和 `catch` 是成对使用的。
如果在 `try` 块中发生异常，程序会像遇到运行时错误一样立即停止执行，但不是作为运行时错误，而是执行 `catch` 块中的处理。
即使在 `try` 块中调用的函数发生了异常，也同样只会执行最内层 `try` 块对应的 `catch` 块的处理。
如果没有发生异常，`catch` 块的处理不会执行。
```
try {
  local isError = true;
  if(isError){
    throw new Error();
  }
  return "没有发生错误";
}
catch (err) {
  return "捕获到错误：{err.ToString()}";
}
```

在这个例子中，通过改变 isError 变量，可以使用非错误情况下 try 块的 return，或者在发生错误中断处理时使用 catch 块的 return。
`catch (err) { }` 中的 err 是一个指定名称的局部变量，会将错误内容写入其中。如果不需要，可以写成 `catch { }`。
无论哪种情况，都不会成为“运行时错误”。

无论是否有异常，可能都会有需要执行的处理。在这种情况下，可以使用 finally 块。 
当 try 块没有异常而顺利结束，或者在发生异常并执行完 catch 块后，finally 块都会被执行。 
特殊之处在于，即使在某个块中使用了 return 语句，finally 块也会先执行，然后函数才会退出。
```
try {
}
catch(err) {
}
finally {
  // 在这里写点什么
}
```

其他要点
* 在 catch 块中也可以使用 `throw err;`重新抛出异常。
  * 在这种情况下，会被更上层的 try-catch 处理，如果没有处理，则会发生运行时错误。

# 附加功能组
新添加了 std单元，使其在人格开发中的优先级低于 system单元（如传统的 `TalkTimer` 等所属的单元）。
与 system 单元不同，std单元不会自动隐式使用，因此建议通过 `unit` 关键字来使用，或者在使用文件中写入 `use` 语句。

## unit.std.File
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


## unit.std.JsonSerializer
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

## unit.system.Error  
异常的基类。只有该类及其派生类才可以使用 `throw` 语句。否则会导致“无法使用 throw”的执行错误。  
目前功能比较简单，后续可能会允许放入更多数据。  

```
new Error("消息");
new Error();
```
构造函数参数可以指定错误消息。省略时也可以正常运行。  

```
local e = new Error();
e.ToString();
```
`ToString()` 用于获取构造函数中传入的错误消息。  

## unit.system.RuntimeError  
由 aosora 侧抛出的异常。继承自 `Error`。  
可以通过实例类型判断来区分该异常是由 aosora 抛出的，还是由 Ghost 侧脚本抛出的。  

```
try {
  // ...
}
catch(err) {
  if(err.InstanceOf(RuntimeError)) {
    // aosora 的错误
  }
  else {
    throw err;
  }
}
```

# foreach 文
这是用于数组和关联数组循环的新功能。
以 `foreach(local 变量名 in 对象) { }` 的形式编写时，会将目标数组的元素内容赋值给变量并对数组的每个元素进行循环。

`foreach` 目前只能用于数组和关联数组。
用于关联数组时，内容的添加顺序和循环顺序不一定匹配。

```
local items = [1,2,3];
local result = 0;
foreach(local a in items) {
   result += a;
}
```

如果用逗号指定第二个变量名，第二个变量将存储数组的索引或关联数组的键。
即使只想要键，也不能省略第一个变量，所以请随意指定一个占位符。
```
local items = [1,2,3];
local result = 0;
foreach(local value, key in items) {
  result += value;
}
```

*如果省略`local`关键字，则写入外部作用域变量。
* `foreach`循环的对象不能做任何会改变其间元素数量的操作。
  * 尝试进行操作时会发生错误。

# null合并运算符
`??` 称为null合并运算符。`a ?? b` 的表达式中，如果a不为null，则返回a；如果a为null，则返回b。
如果 a 不为 null，则此时结果已确定，因此不会对 b 进行求值。

仅当值为null时，才可使用此功能来分配其他值。
```
local A = null;
local B = "test";

local a = A ?? B; // "test"
```

`??=` 是一个像 `+=` 一样兼具赋值功能的表达式。
如果当前值为null，则赋值为右侧的值；如果当前值不为null，则重新赋值为当前值。 

# 结束处理
在苍空卸载时，现在会在保存存档数据之前触发`OnAosoraUnload`事件。适合在程序结束时执行某些处理。  

但是，如果将变量保存在其他地方，并在`OnAosoraUnload`中反映到`Save.Data`……这种做法应该谨慎。
即使此处发生错误，也只能直接结束人格。但这样的话`OnAosoraUnload`的处理会在中途结束，可能会导致保存数据被写入时出现意外的半完成状态。
因此，在人格运行过程中，及时更新`Save.Data`会更可靠。