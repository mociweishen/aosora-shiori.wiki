# 非SAORI插件
> [!WARNING]
> 当前功能处于试验性实现阶段，正在征集意见。  
> 由于版本检查机制尚不完善且计划进行不兼容的变更，请务必谨慎使用。  
> 欢迎通过Issue反馈bug或提出建议。

苍空准备提供「非SAORI」的功能扩展（以下简称插件）。  
当前为试验性实现且处于意见征集阶段，但可以通过试验性实现进行验证。

## 「非SAORI」特性
与SAORI的区别及优势如下。
特别是通过专为苍空设计，可以获得更广泛的数据访问权限。

* 仅限苍空专用，其他SHIORI不可用
* 支持相互调用
  * 可从插件调用苍空函数
* 本机数据交换
  * 无需像SAORI那样转换为明文，可直接处理原数据类型
  * 可访问关联数组和线性数组
* 提供模板和封装库
  * 提供C++/Rust示例，可快速开始开发

## 如何使用插件
您可以使用PluginManager将插件DLL加载到相对路径中的人格中。
加载函数根据插件端实现返回不同的结果，请参阅每个插件的用法。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```

## 开发方法
提供C++和Rust封装库及示例，建议参考示例代码和库注释进行开发。

### 通用注意事项
* （与SAORI相同）为避免SSP崩溃，请确保插件侧处理所有异常（C++异常、Rust panic、内存违规等）
* 字符串使用`UTF-8`编码
  * Rust无需特殊处理，C++需设置编译选项 `/utf8`
* 不支持异步处理
  * 虽不限制插件创建线程，但与苍空的通信必须在插件函数被调用期间在该线程内完成

## 使用C++开发
`aosora-shiori.sln`中的`aosora-plugin-sample`项目是最简示例。  
修改后编译即可生成插件，编译结果会输出到ssp/ghost/test/ghost/master目录下的`plugin_sample.dll`。

`aosora-plugin-wrapper-cpp`是开发插件的封装库，插件项目需引用该库。

### aosora_plugin_get_version()
这是一个版本检查函数，在加载插件时自动执行，属于必须实现的强制功能。
如果 `CheckBinaryCompatibility()` 返回 `true`，则必须调用 `VersionCheckOk()` 以确认版本兼容性。示例代码如下：
```
if (!versionInfo.CheckBinaryCompatibility()) {
    return;
}
versionInfo.VersionCheckOk();
```
默认情况下，`versionInfo` 会接收苍空的版本信息，因此在通过 `CheckBinaryCompatibility()` 完成包装库的检查后，开发者可自行追加版本验证逻辑。
若未调用 `VersionCheckOk()`，苍空将判定插件版本不兼容并停止加载。

### aosora_plugin_load()
当插件版本检查成功，且苍空系统指示启动插件时调用此函数，属于必须实现的功能。
在此处进行必要的信息准备，并返回代表插件实体的对象。
```
auto m = accessor.CreateMap(); // 1.
m.MapSetValue("TestFunction", accessor.CreateFunction(TestFunction)); // 2.
accessor.SetReturnValue(m); // 3.
```
1. 创建关联数组
2. .从c++实现的函数创建一个可在天空中调用的函数对象，并将其存储在关联数组中，键为`"TestFunction"`。
3. 使用`SetReturnValue()`指定作为`aosora_plugin_load()`执行结果返回的对象。

从苍空来看插件是这样使用的。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```
`TestFunction`连接到插件提供的c++端函数，调用时调用插件端函数。

所有交互通过`aosora::AosoraAccessor`类完成，其功能详见类注释。  
此外，`AosoraAccessor` 创建的苍空数据（例如函数或关联数组）不需要显式销毁。（由智能指针和垃圾回收机制自动处理）。

也有去掉智能指针的raw实现（`AosoraAccessor`定位为`raw`实现的包装），但是难度很高，优点也很微妙，所以省略说明。

### aosora_plugin_unload()
非必须实现。插件卸载时若存在该函数会被调用，无参数。

## 使用Rust开发
> [!NOTE]
> 开发者为Rust初学者。好难啊！

aosora-plugin-rust-sample文件夹包含最简示例。  
运行build.bat进行构建（使用Cargo构建并复制到示例目录）。

### aosora_plugin_get_version()
这是版本检查函数，在加载插件时执行，属于必须实现的功能。
按照实现要求，若 `check_binary_compatibility()` 返回 `true`，则需调用 `version_check_ok()`。
```
#[no_mangle]
pub extern "C" fn aosora_plugin_get_version(version_info: aosora::PluginVersionInfo) {
	if version_info.check_binary_compatibility() {
		version_info.version_check_ok();
	}
}
```
默认情况下，`version_info` 会接收苍空的版本信息，因此在通过 `check_binary_compatibility()` 完成包装库的检查后，开发者可自行追加版本验证逻辑。

若未调用 `version_check_ok()`，苍空将判定插件版本不兼容并停止加载。

### aosora_plugin_load()

当插件版本检查通过且苍空系统指示启动插件时调用此函数，属于必须实现的功能。
在此函数中需完成必要的初始化操作，并返回代表插件实体的对象。

示例实现如下：
```
accessor.proc(|| {  // 1.
		let map = accessor.create_map();    // 2. 
		map.set_value_with_string_key("TestFunction", &accessor.create_function(None, test_function))?; // 3.

		return Ok(Some(map));   // 4/
	});
```

1. 使用 `proc()` 包装处理流程，是将 Result&lt;T&gt;  结果传递至苍空的包装器。看内容就能理解，也有不强制使用的方法。
2. 创建关联数组
3. 将 Rust 实现的函数包装为苍空可调用的函数对象，并以 `"TestFunction"` 为键名存入数组。
4. 将作为 `aosora_plugin_load()` 执行结果返回的对象以 Result 格式返回。

从苍空来看，插件是这样使用的。
```
plugin = PluginManager.Load("plugin_sample.dll");
plugin.TestFunction();
```
此时 `TestFunction` 将直接关联到插件内的 Rust 函数，实现跨语言调用。

插件与苍空的交互全部通过 `aosora::AosoraAccessor` 类完成，具体功能请参阅该类注释
通过 `AosoraAccessor` 创建的数据（如函数/关联数组）无需手动释放，由 Rust 的对象管理机制和苍空的垃圾回收系统自动处理
底层存在未封装版本（`AosoraAccessor` 实为封装层），但因实现复杂且优势有限，此处不做赘述
