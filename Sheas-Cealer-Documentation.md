## TL;NR (如果看不懂下面的教程请照着这条做)
点**浏览路径**，找到 Edge (msedge.exe) 或者 Chrome (chrome.exe)，点**更新规则**，弹窗点**确定**，点**启动伪造**，Enjoy!

## 前期准备
软件运行依赖 .Net8 运行环境 (Runtime 和 SDK)，如有需要可在[此处](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)下载

## 填写浏览器路径
点击输入框左侧按钮切换设置模式，直到输入框中出现**文件路径**的提示，在输入框中填入任意一个以 Chromium 作为内核的浏览器的 绝对路径 (包括但不限于 [Chrome](https://www.google.com/intl/zh-CN/chrome/)，[Edge](https://www.microsoft.com/zh-cn/edge)，[Brave](https://brave.com/zh/download/)) 即可，点击**浏览路径**可以通过选择所需文件的方式完成填写

## 填写上游链接 (如果不清楚如何填写请不要修改)
点击输入框左侧按钮切换设置模式，直到输入框中出现**上游链接**的提示，在输入框中填入任意一个上游伪造规则的链接即可，这个链接会在更新规则时作为更新源使用，点击**重置链接**可以将上游链接还原为默认设置 (默认为[内置伪造规则](https://github.com/SpaceTimee/Cealing-Host)的[上游镜像链接](https://gitlab.com/SpaceTimee/Cealing-Host/raw/main/Cealing-Host.json)，内置伪造规则包含大部分主流网站，Sheas Cealer 每次发行新版时也会默认内置最新的内置伪造规则)

## 填写额外参数 (如果不清楚如何填写请留空)
点击输入框左侧按钮切换设置模式，直到输入框中出现**额外参数**的提示，在输入框中填入任意额外的 Chromium 启动参数即可，这些参数会在启动 SNI 伪造时与 伪造所需的参数 一起注入浏览器，点击**清除参数**可以将额外参数清空

## 启动 SNI 伪造
点击**启动伪造**将自动打开所选浏览器，此时便可在打开的浏览器中 根据伪造规则 直连访问 SNI 伪造后的网站，浏览器打开后 Sheas Cealer 将自动关闭，可以通过长按**启动伪造**阻止 Sheas Cealer 自动关闭

## 编辑伪造规则 (如果不清楚如何编辑请不要修改)
点击**编辑规则**将自动打开软件根目录下的 Cealing-Host.json 文件，该文件包含多个数组，每个数组包含三个元素，三个元素分别为 需要被 SNI 伪造的域名数组 (如有重复，优先匹配靠上的域名数组) (后两个元素完全相同的域名可放置在同一个域名数组中)、域名被 SNI 伪造后的文本 (无特定要求可空着不填 (>= 1.1.0) 或在保证不重复的前提下随意填写)、域名所对应的可用 ip地址，修改后保存 (0.0.0 ~ 1.0.1 还需重启软件) 即可生效

## 更新伪造规则
点击**更新规则**将自动向上游链接同步最新的 Cealing-Host.json 文件 (伪造规则) (>= 1.1.0)，通过 Sheas Cealer Setup 的方式更新 Sheas Cealer 本体时 已有的伪造规则不会被覆盖 (< 1.1.0 仅可通过手动修改覆盖的方式更新伪造规则)

## 软件不适用于
* 所有 网站可用的 ip地址 均被 ip封锁 的网站
* 所有 网站可接受的 SNI信息 均被 SNI阻断 的网站
* 所有 网站可接受的 SSL/TLS证书 均无法直连获取的网站 (如果你愿意让 Sheas Cealer 直连你的网站，请不要将 SSL/TLS 加密模式设置的过于严格)

## 启动参数
* -b: 浏览器路径 (BrowserPath)
* -u: 上游链接 (UpstreamUrl)
* -e: 额外参数 (ExtraArgs)

> 例如: .\Sheas-Cealer -b "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" -u "https://gitlab.com/SpaceTimee/Cealing-Host/raw/main/Cealing-Host.json" -e "--proxy-server=\\"127.0.0.1\\""

## 窗口热键
* 关闭任何子窗口: Esc
* 关闭主窗口: Ctrl+W