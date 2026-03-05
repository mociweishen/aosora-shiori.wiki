# OverloadedFunctionList
是由 `function Name {...}` 语法或 `talk Name {...}` 语法生成的特殊对象，具有从组内元素中随机选择一个且避免重复的功能。

也可以使用 Random.CreateSelector() 创建。

如果以函数形式被调用，则选择其中的一个元素，并调用该函数。如果不是函数，则直接返回该元素。

## length
获取元素数量。
```
function FuncA {
    return 1;
}

function FuncA {
    return 2;
}

local num = FuncA.length;   // 2
```

## UseNoOverwrappedRandom()
指定使用带有避免重复功能的随机方式来选择项目。这个设置默认是启用的。
```
function FuncA {
    return 1;
}

//避免重复
FuncA.UseNoOverwrappedRandom();
```

## UseOverwrappedRandom()
指定使用不避免重复的随机方式来选择项目。  

## IsNoOverwrappedRandom()
如果使用了带有重复回避的随机，则返回 true，否则返回 false。

## IsOverwrappedRandom()
如果使用不避免重复的随机，则返回true，否则返回false。

## ShuffleOverwrap()
重置重复回避状态，使已抽取的元素可以再次被抽取。
即使不使用这个功能，当因为避免重复而没有剩余元素时，也会自动重置重复回避并进行随机抽取，所以只在想要手动重置时使用。

## Clear()
把列表内部的所有元素都清除，使其变成空的列表。

## Add()
将指定的元素添加到参数中。也可以在第二个参数中传递一个函数作为触发条件。

## AddRange()
通过指定线性数组作为参数，可以一次性添加多个元素。第二个参数可以传入一个函数作为发生条件。（发生条件只有一个，会应用于所有要添加的元素）
* 可以作为 AddRange 参数使用的只有线性数组，不能使用 OverloadedFunctionList。
