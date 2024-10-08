1. **SNI 伪造**: 即[域前置技术](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%89%8D%E7%BD%AE)，通过修改 SNI 头的方式可有效抵御中间人攻击，但 Sheas Cealer 不应用于规避审查

2. **伪造规则 / Cealing Host**: 即 Sheas Cealer 安装根目录下的 Cealing-Host.json 配置文件，定义了 Sheas Cealer 应对哪些网站进行 SNI 伪造 以及如何伪造，该文件可通过点击 Sheas Cealer 主窗口上的**编辑本地规则**和**编辑上游规则**按钮打开，有关如何如何编辑 Cealing-Host.json 的相关文档，请参阅 [Sheas Cealer Documentation](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Documentation#%E7%BC%96%E8%BE%91%E4%BC%AA%E9%80%A0%E8%A7%84%E5%88%99-%E5%A6%82%E6%9E%9C%E4%B8%8D%E6%B8%85%E6%A5%9A%E5%A6%82%E4%BD%95%E7%BC%96%E8%BE%91%E8%AF%B7%E4%B8%8D%E8%A6%81%E4%BF%AE%E6%94%B9)

3. **内置伪造规则**: 即 Sheas Cealer 的默认上游规则，由 Sheas Cealer 官方持续维护

4. **Cealing Host 存储库**: 即[该存储库](https://github.com/SpaceTimee/Cealing-Host)，用于管理最新的内置伪造规则，Sheas Cealer 默认使用该存储库的伪造规则作为上游规则