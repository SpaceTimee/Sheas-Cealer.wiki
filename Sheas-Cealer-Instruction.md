## 前期准备
软件运行依赖 .Net5 运行环境 (Runtime 和 SDK)，如有需要可在[此处](https://dotnet.microsoft.com/zh-cn/download/dotnet/5.0)下载

## 启动 SNI 伪造
在输入框中填入任意一个以 Chromium 作为内核的浏览器的 绝对路径 (包括但不限于 [Chrome](https://www.google.com/intl/zh-CN/chrome/)，[Edge](https://www.microsoft.com/zh-cn/edge)，[Brave](https://brave.com/zh/download/))，点击**启动伪造**将自动打开所选浏览器，此时便可在打开的浏览器中 根据伪造规则 直连访问 SNI 伪造后的网站

## 编辑伪造规则 (如果不清楚如何编辑请不要修改)
点击**伪造规则**将自动打开软件根目录下的 Cealing-Host.json 文件，该文件包含多个数组，每个数组包含三个元素，三个元素分别为 需要被 SNI 伪造的域名数组 (如有重复，优先匹配靠上的域名数组) (后两个元素完全相同的域名可放置在同一个域名数组中)、域名被 SNI 伪造后的文本 (不可重复) (无特定要求可在保证不重复的前提下随意填写)、域名所对应的 ip地址，修改后保存 (0.0.0 ~ 1.0.1 版本还需重启软件) 即可生效

> 注: 内置伪造规则已包含部分主流网站，可在 [Cealing Host 仓库](https://github.com/SpaceTimee/Cealing-Host) 获取最新的内置伪造规则，Sheas Cealer 每次发行新版时将同步使用该仓库的内置伪造规则，但自动更新时已有的伪造规则并不会被覆盖，因此如有更新伪造规则的需要应手动覆盖或修改

## 启动 Clash 代理 (如果不清楚如何使用请不要开启)
SNI 伪造后部分网站可能因 SSL 证书不匹配 而依然无法打开 (例如 [Pixiv](https://www.pixiv.net/))，点击**启动代理**将自动开启一个 Clash 本地空代理，此时便可正常直连访问因 SSL 证书不匹配 而无法打开的网站，点击**停止代理**即可自动关闭代理

## 编辑代理规则 (如果不清楚如何编辑请不要修改)
点击**代理规则**将自动打开软件根目录下的 config.yaml 文件，该文件的文档请参阅 [Clash Configuration](https://github.com/Dreamacro/clash/wiki/configuration)，修改后保存即可生效

> 注: 内置代理规则不包含任何第三方节点信息，如果你通过配置代理规则的方式来实现正向代理，即代表你已知晓并愿意承担该行为所带来的法律风险，并承诺你所做的一切行为与开发者无关，另外，与伪造规则相同，自动更新时已有的代理规则不会被覆盖，可在 [config.yaml 代码片段](https://gist.github.com/SpaceTimee/eb35632e4e628ea471df9bf3f15c3108) 获取最新的内置代理规则

## 软件不适用于 (未配置正向代理之前)
1. 被 ip封锁 的网站
2. 所有 网站可接受的 SNI信息 均被 SNI阻断 的网站

## 窗口热键
* 关闭任何子窗口: Esc
* 关闭主窗口: Ctrl+W