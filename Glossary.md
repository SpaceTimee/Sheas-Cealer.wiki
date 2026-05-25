# 术语

1. **SNI 伪造**: 即[域前置技术](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%89%8D%E7%BD%AE)，通过修改 SNI 头的方式可有效抵御中间人攻击，但 Sheas Cealer 不应用于规避审查

2. **伪造规则 / Cealing Host**: 即 Sheas Cealer 安装目录下的 Cealing-Host-*.json 配置文件 (星号为通配符)，定义了 Sheas Cealer 应对哪些网站进行 SNI 伪造 以及如何伪造，Sheas Cealer 按字母顺序依次读取所有伪造规则，有关如何如何编辑伪造规则，请参阅 [Sheas Cealer Documentation](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Documentation#%E7%BC%96%E8%BE%91%E4%BC%AA%E9%80%A0%E8%A7%84%E5%88%99-%E5%A6%82%E6%9E%9C%E4%B8%8D%E6%B8%85%E6%A5%9A%E5%A6%82%E4%BD%95%E7%BC%96%E8%BE%91%E8%AF%B7%E4%B8%8D%E8%A6%81%E4%BF%AE%E6%94%B9)

3. **本地伪造规则 & 上游伪造规则**: 本地伪造规则即 Sheas Cealer 安装目录下的 Cealing-Host-L.json 配置文件，用于存放用户的自定义规则，可通过点击 Sheas Cealer 主窗口上的**编辑本地规则**打开，点击**更新上游规则**不会对该文件造成影响。上游规则即 Sheas Cealer 安装目录下的 Cealing-Host-U.json 配置文件，用于与上游规则源同步，可通过点击 Sheas Cealer 主窗口上的**编辑上游规则**打开，点击**更新上游规则**会从上游链接下载伪造规则并覆盖该文件。本地伪造规则的优先级高于上游伪造规则

3. **内置伪造规则**: 即 Sheas Cealer 默认的上游规则，由 Sheas Cealer 官方持续维护

4. **Cealing Host 存储库**: 即[该存储库](https://github.com/SpaceTimee/Cealing-Host)，用于管理最新的内置伪造规则，Sheas Cealer 默认使用该存储库 (或其镜像) 作为上游规则