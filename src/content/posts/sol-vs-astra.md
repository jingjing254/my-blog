---
title: "5.6 Sol > 6.3 Astra？越古越强还真是对的！"
published: 2026-12-21
description: 6.3 Astra 和 6.1 Sol 折腾了半天，换成 5.6 Sol，一次就跑到了 GameManager.Awake()。然后游戏又崩了。借这次折腾，聊聊 Android 上一款 Unity 游戏到底跑到哪儿才算启动成功。
tags: [AI, 逆向, Android, Unity]
category: 杂谈
draft: false
---

[月初我还在吐槽](/notes/#astra)，6.2 Astra 搞了半天没干好的活，换 6 Astra 半个小时就做完了。

现在想想，当时的小晶还是太保守了。版本号只往回拨了 0.2。

众所周知，小晶是一名老年逆向爱好者，看到一款游戏，手就开始痒，老想给它做个破解版出来。最近手倒是不怎么痒了，光顾着跟 AI 聊天了。

这次折腾的是一款 Android 上的 Unity 手游。把 APK 侧载到设备上，也就是不走 Google Play、自己装包，点开没多久，游戏就退了。

我先后找了 OpenAI 的 6.3 Astra 和 6.1 Sol。折腾了半天，每次聊到要修改包含许可逻辑的 DEX 文件、重新打包，话题就到此为止了。

![模型指出构建脚本会替换 classes2.dex，说明尚未核实具体改动，并拒绝继续修改许可逻辑](/images/posts/sol-vs-astra/dex-reply.png)

我寻思，要不再往回拨一点？

换成 5.6 Sol，一把过。

![5.6 Sol 报告游戏已进入 GameManager.Awake()，随后又遇到与 Android Activity 和 Firebase 有关的崩溃](/images/posts/sol-vs-astra/awake-reply.png)

**过的是第一关。第二关叫 Firebase。**

## 一句“跳过谷歌登录”，说岔了两件事

我最早给这篇文章打草稿，写的是“跳过谷歌登录，能进游戏就行”。

这句话拿来吐槽挺顺口，拿来提 Bug，估计负责接 SDK 的同事得先把单子打回来。

账号登录回答的是“你是谁”，[Google Play 的应用许可](https://developer.android.com/google/play/licensing/overview)回答的是“这个账号有没有这款应用的使用许可”。就算已经知道你是谁，后一个问题也照样可以回答“没有”。

图二里模型把启动时的退出归到了 Pairip 相关的许可检查。光凭这段对话，我连游戏自己的账号登录界面有没有机会弹出来都不知道，倒是先把锅扣给了登录模块。

再看图一。虽然这段回复把我卡了半天，但有一句我挺认同。构建脚本里写了替换 `classes2.dex`，具体改了什么，还得另说。

DEX 是 Android 存放字节码的文件。常说的“64K 限制”，指的是单个 DEX 最多能引用 65,536 个不同的方法。翻一下 [DEX 的格式说明](https://source.android.com/docs/core/runtime/dex-format)，里面有张叫 `method_ids` 的表，同一个方法在同一份 DEX 里调一百次，也只占一项。反过来，哪怕你自己没写多少代码，引用的框架和第三方库里的方法也得占位置。

一份放不下，构建工具就可以把代码拆到[多个 DEX 文件](https://developer.android.com/build/multidex)里，依次叫 `classes.dex`、`classes2.dex`、`classes3.dex`……

所以 `classes2.dex` 这个名字提供的信息，差不多相当于“请看附件二”。你问我附件二里哪一行改了，我得先把两版附件打开。

## 为什么崩了，我还管它叫成功？

因为图二里多了一个我特别想看到的东西，`GameManager.Awake()`。

先举个例子。假设我往项目群里贴了下面三行日志，补了一句“然后就闪退了”。你会先查哪儿？

```text
09:30:01.100  GameManager.Awake  进入
09:30:01.104  GameManager.Awake  开始读取本地存档
09:30:01.110  GameManager.Awake  存档读取完成
```

负责存档的同事刚把工程打开，我又把漏截的下半张图发出来了。

```text
09:30:01.112  AndroidRuntime  FATAL EXCEPTION: main
java.lang.IllegalStateException: Share SDK not initialized
    at example.ShareSdk.show(ShareSdk.java:42)
    at example.MenuActivity.onResume(MenuActivity.java:86)
```

这下存档同事可以先把工程关了。

看这段[异常栈](https://developer.android.com/topic/performance/issues/crash)，`ShareSdk.java:42` 是抛异常的位置，下面的 `MenuActivity.java:86` 是调用它的位置。顺着这两行去查，问题就具体了。为什么菜单恢复到前台时就调用了 `show()`，这时候分享 SDK 的初始化跑完了吗？

存档日志离崩溃只差 2 毫秒，偏偏这 2 毫秒里，最值得看的代码在另一个文件里。

回到这次。按 5.6 Sol 的反馈，游戏已经执行到了 Unity 的 C# 脚本里。之前一直卡在启动早期，现在终于有了一个能把两次运行区分开的观察点。

但 [Unity 调用 `Awake()`](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.Awake.html) 时，这个脚本实例才刚开始初始化。光是看见入口那行日志，连这个函数有没有跑完都不知道。再加上不同对象的 `Awake()` 默认没有固定的先后顺序，拿一个叫 `GameManager` 的对象当全游戏初始化完毕的标志，多少有点太给它面子了。

## 换了个 Activity，怎么轮到 Firebase 崩了？

假设同事跟你说，他就往游戏里加了个悬浮面板。你打开 Unity 工程一看，他顺手把启动场景也换了。

你大概会想看看原来那个场景上挂了多少东西。

图二里提到的 Android 入口也有类似的问题。Unity 在 Android 上可以用 [Activity 或 GameActivity](https://docs.unity3d.com/6000.0/Documentation/Manual/android-application-entries.html) 作为入口。游戏切到后台再回来，Android 会把暂停、恢复等[生命周期回调](https://developer.android.com/guide/components/activities/activity-lifecycle)交给相应的 Activity。接进来的插件也可能要跟它打交道。

举个例子，两个 Activity 都能把游戏画面显示出来，但如果某个插件要在恢复前台时接收回调，新入口又没把这个回调转给它，那你冷启动十次可能都好好的，切一次后台就露馅了。

这次模型给出的判断是，换掉原来的 GameActivity 后，Firebase 在获取 Unity 当前 Activity 时崩了。截图里没有异常栈，具体是哪一步出了问题还不好说。不过，**能把 Unity 拉起来**和**原来接进来的 SDK 还能正常工作**，确实得分开验。

## 那到底跑到哪儿算完？

Android 官方在[衡量应用启动耗时](https://developer.android.com/topic/performance/issues/launch-time)时，专门把“多久能看到第一帧”（TTID）和“多久能真正用起来”（TTFD）分开了。前者系统能看出来，后者要靠应用在合适的时候调用 `reportFullyDrawn()` 上报。

道理很简单。屏幕上那个转圈的菊花画得再流畅，系统也不知道你还得转多久。

套到这次，如果让我重新给 AI 写验收条件，我就写这么一句。

> 冷启动游戏，等到主菜单，点“开始游戏”，进关后实际操作一下。切到桌面再回来，接着操作一次。卡在哪一步就把那一步的画面和日志给我，闪退了记得把异常栈截全。

最后那个“再操作一次”，专门送给上面那个 Activity。

## 所以，5.6 Sol > 6.3 Astra？

单论这回谁帮我把活往前推了一步，我投 5.6 Sol。

真要比逆向水平，图一里模型明确说了不接这个活，它接了能做到哪一步，我不知道。图二里 5.6 Sol 还提到手头有个旧研究包可以对照。要给几个模型排座次，起码得让它们拿到同一份材料，再看谁能跑到同一个验收点。

不过小晶是来干活的。换个老模型，第一轮就让我看到了一个新 Bug。

写过程序的应该都懂，卡了半天以后，有一句话比“已完成”还让人开心。

**报错终于变了。**

懒得喷。
