## TL;NR (如果看不懂下面的教程就照着这个做)
点浏览，找到 Edge (msedge.exe) 或者 Chrome (chrome.exe)，点**更新规则**，弹窗点确定，点**启动伪造**，Enjoy!

## 前期准备
软件运行依赖 .Net8 运行环境 (Runtime 和 SDK)，如有需要可在[此处](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)下载

## 启动 SNI 伪造
在输入框中填入任意一个以 Chromium 作为内核的浏览器的 绝对路径 (包括但不限于 [Chrome](https://www.google.com/intl/zh-CN/chrome/)，[Edge](https://www.microsoft.com/zh-cn/edge)，[Brave](https://brave.com/zh/download/))，点击**启动伪造**将自动打开所选浏览器，此时便可在打开的浏览器中 根据伪造规则 直连访问 SNI 伪造后的网站

## 编辑伪造规则 (如果不清楚如何编辑请不要修改)
点击**编辑规则**将自动打开软件根目录下的 Cealing-Host.json 文件，该文件包含多个数组，每个数组包含三个元素，三个元素分别为 需要被 SNI 伪造的域名数组 (如有重复，优先匹配靠上的域名数组) (后两个元素完全相同的域名可放置在同一个域名数组中)、域名被 SNI 伪造后的文本 (无特定要求可空着不填 (>= 1.1.0) 或在保证不重复的前提下随意填写)、域名所对应的 ip地址，修改后保存 (0.0.0 ~ 1.0.1 版本还需重启软件) 即可生效

## 更新伪造规则
点击**更新规则**将自动向上游 [Cealing Host 仓库](https://github.com/SpaceTimee/Cealing-Host) 同步最新的 Cealing-Host.json 文件 (内置伪造规则) (>= 1.1.0)，内置伪造规则已包含大部分主流网站，Sheas Cealer 每次发行新版时也会默认内置最新的内置伪造规则，但通过 Sheas Cealer Setup 的方式更新时已有的伪造规则并不会被覆盖 (< 1.1.0 的钉子户们仅可通过手动修改覆盖的方式更新伪造规则)

## 软件不适用于
1. 所有 网站可用的 ip地址 均被 ip封锁 的网站
2. 所有 网站可接受的 SNI信息 均被 SNI阻断 的网站

## 窗口热键
* 关闭任何子窗口: Esc
* 关闭主窗口: Ctrl+W