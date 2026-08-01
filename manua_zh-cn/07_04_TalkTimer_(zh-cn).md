# TalkTimer

用于启动对话的计时器。用于触发未被直接定义为SHIORI Event的抚摸反应和随机对话。
```
// 在读取存档数据后执行的事件
// 如果没有特别的理由，建议在这个时机设置TalkTimer
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.KeyRandomTalkIntervalSeconds = 120;

  TalkTimer.NadenadeTalk = OnNadenade;
}
 
talk RandomTalk {
  随机对话。
}
 
talk OnNadenade {
  被摸了。
}
```

## TalkTimer.RandomTalk

您可以设置一个函数，作为随机对话调用。

## TalkTimer.RandomTalkHandler

您可以设置在触发随机对话时调用的函数。  
如果未设置或为 null，则使用 `TalkTimer.CallRandomTalk()` 来触发随机对话。

通常不需要设置此项，但当您希望在 TalkTimer 触发随机对话的时机执行任意处理时，可以使用它。  
返回值将成为随机对话，因此可以像下面这样，在执行某些任意处理之后再执行随机对话：
```
TalkTimer.RandomTalkHandler = function {

// 某些处理....

return TalkTimer.CallRandomTalk();
};
```
您也可以不使用 `TalkTimer.CallRandomTalk()`，而是让其说出任意内容。  
不过，`TalkTimer.CallRandomTalk()` 还具有重置 `TalkTimer.RandomTalkElapsedSeconds` 的作用，因此如果不使用它，请自行重置。否则 `RandomTalkHandler` 会被连续调用。

## TalkTimer.KeyRandomTalkIntervalSeconds

随机对话的间隔秒。指定为0则禁用随机对话。

## TalkTimer.RandomTalkElapsedSeconds

自上次随机对话以来经过的秒数。  
当超过 `KeyRandomTalkIntervalSeconds` 时，将触发随机对话。
也可以在更新 `KeyRandomTalkIntervalSeconds` 等情况下，手动设置为0进行重置。

## TalkTimer.NadenadeTalk

指定触发抚摸对话时所调用的函数。

## TalkTimer.NadenadeMoveThreshold

当同一触摸反应的 `OnMouseMove` 事件持续发生时，超过此值的次数会触发触摸对话。  

总之就是对被抚摸的敏感程度。默认值为50。  

当 `OnMouseLeave`(鼠标移出)、`OnMouseHover`(悬停)或其他判定的 `OnMouseMove` 出现时，从0开始重新计数。  

## TalkTimer.NadenadeActiveCollision

当前触发抚摸反应的判定区域的标识符。

不推荐从脚本直接写入。

## TalkTimer.NadenadeMoveCount  

当前已经发生的 `OnMouseMove` 事件次数，用于与 `NadenadeMoveThreshold` 进行比较。

不推荐从脚本直接写入。

## TalkTimer.RandomTalkQueue
一个数组结构，如果数组中有元素，则在触发随机对话时，会移除并执行队列中的第一个元素，而不是执行 `RandomTalk`。
用于想要预定接下来的对话时。
```
talk FirstTalk{
  %{ TalkTimer.RandomTalkQueue = [SecondTalk, ThirdTalk]; }
  1st talk
}

talk SecondTalk {
  2nd talk
}

talk ThirdTalk {
  3rd talk
}
```

## TalkTimer.CallRandomTalk()
调用随机对话并返回结果。
如果有 `RandomTalkQueue`，则会像定时器触发对话时一样使用它，并重置随机对话定时器。
当从菜单等地方触发随机对话时，如果希望实现与随时间推移触发的随机对话相同的效果，就可以使用此功能。 
