## TL;NR (如果看不懂下面的教程请照着这条做)
* 如果输入框中已有内容，点**更新上游规则**，弹窗点**确定**，点**启动伪造**，Enjoy!
* 如果输入框中没有内容，点**浏览路径**，找到 Edge (msedge.exe) 或者 Chrome (chrome.exe)，点**更新上游规则**，弹窗点**确定**，点**启动伪造**，Enjoy!

## 前期准备
1. 为了便于理解，阅读本教程前推荐先阅读 [Sheas Cealer Dictionary](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Dictionary)
2. 软件运行依赖 .Net8 运行时 (.NET Desktop Runtime)，如有需要可在[此处](https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/runtime-desktop-8.0.8-windows-x64-installer)下载 (Win10 用户安装后需重启系统才能生效)

## 填写浏览器路径 (如果不清楚如何填写请参考 [TL;NR](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Documentation/_edit#tlnr-%E5%A6%82%E6%9E%9C%E7%9C%8B%E4%B8%8D%E6%87%82%E4%B8%8B%E9%9D%A2%E7%9A%84%E6%95%99%E7%A8%8B%E8%AF%B7%E7%85%A7%E7%9D%80%E8%BF%99%E6%9D%A1%E5%81%9A))
点击输入框左侧按钮切换设置模式，直到输入框中出现**文件路径**的提示，在输入框中填入任意一个以 Chromium 作为内核的浏览器的 绝对路径 (包括但不限于 [Chrome](https://www.google.com/intl/zh-CN/chrome/)，[Edge](https://www.microsoft.com/zh-cn/edge)，[Brave](https://brave.com/zh/download/)) 即可，点击**浏览路径**可以通过选择文件的方式完成填写

## 填写上游链接 (如果不清楚如何填写请不要修改)
点击输入框左侧按钮切换设置模式，直到输入框中出现**上游链接**的提示，在输入框中填入任意一个上游伪造规则的链接即可，这个链接会在更新上游规则时作为更新源使用，点击**重置链接**可以将上游链接还原为默认设置 (默认为[内置伪造规则](https://github.com/SpaceTimee/Cealing-Host)的[上游镜像链接](https://gitlab.com/SpaceTimee/Cealing-Host/raw/main/Cealing-Host.json)，内置伪造规则包含大部分主流网站)

## 填写额外参数 (如果不清楚如何填写请留空)
点击输入框左侧按钮切换设置模式，直到输入框中出现**额外参数**的提示，在输入框中填入任意额外的 Chromium 启动参数即可，这些参数会在启动 SNI 伪造时与 伪造所需的参数 一起注入浏览器，点击**清除参数**可以将额外参数清空

## 启动 SNI 伪造
点击**启动伪造**将自动打开所选浏览器，此时便可在打开的浏览器中直连访问 根据伪造规则 SNI 伪造后的网站，浏览器打开后 Sheas Cealer 将自动关闭，可以通过长按**启动伪造**阻止 Sheas Cealer 的自动关闭

## 编辑伪造规则 (如果不清楚如何编辑请不要修改)
点击**编辑本地规则**或**编辑上游规则**将自动打开对应的伪造规则文件，每个伪造规则文件最外层由数组包裹，数组内包含多个子数组，每个子数组包含三个元素，这三个元素分别为:
1. 需要被 SNI 伪造的域名数组: 如有重复，优先匹配靠上的域名数组。后两个元素完全相同的规则的域名可放置在同一个域名数组中。星号为通配符，如果需要排除部分域名，可在需要包含的域名后加一个 ^ 再加需要排除的域名 (如 "\*wiki\*.org^\*wiki\*edia.org" 匹配 wikinews.org, www.wiktionary.org, wiki.archlinux.org 等，不匹配 wikipedia.org, www.wikimedia.org, google.com 等) (>= 1.1.2)
2. 伪造后的 SNI Server Name: 除了空着以外不允许重复，无特定要求可空着不填 (>= 1.1.0) 或在保证不重复的前提下随意填写
3. 域名所对应的可用 ip地址: ipv4 和 ipv6 均支持，ipv6 需用方括号包裹 (如 "[2001:1af8:4700:a02b:d::340d]")

修改后保存 (0.0.0 ~ 1.0.1 还需重启软件) 即可生效

> 注: 规则过多会导致浏览器无法打开 (最多大概支持一百条左右)，如果点击**启动伪造**后浏览器没有自动打开，请临时删除部分规则

## 更新伪造规则
点击**更新规则**将自动从上游链接下载最新的伪造规则并覆盖上游伪造规则 (>= 1.1.0)，通过 Sheas Cealer Setup 的方式更新 Sheas Cealer 本体时，已有的伪造规则不会受到影响 (< 1.1.0 仅可通过手动修改覆盖的方式更新伪造规则)

## 进入里 Sheas Cealer
~~**[权限不足，无法查看]**~~

## 软件不适用于
* 所有 网站可接受的 SNI拓展 均被 SNI阻断 的网站 (主要障碍)
* 所有 网站可用的 ip地址 均被 ip封锁 的网站 (目前极少出现)

## 启动参数
* -b: 浏览器路径 (BrowserPath)
* -u: 上游链接 (UpstreamUrl)
* -e: 额外参数 (ExtraArgs)

> 如: .\Sheas-Cealer -b "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" -u "https://gitlab.com/SpaceTimee/Cealing-Host/raw/main/Cealing-Host.json" -e "--proxy-server=\\"127.0.0.1\\""

## 窗口热键
* 关闭任何子窗口: Esc
* 关闭主窗口: Ctrl+W