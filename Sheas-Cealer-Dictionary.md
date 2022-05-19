1. **SNI 伪造**: 即[域前置技术](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%89%8D%E7%BD%AE)，通过修改 SNI 头以规避审查

2. **伪造规则 / Cealing Host**: 即 Sheas Cealer 安装根目录下的 Cealing-Host.json 配置文件，定义了 Sheas Cealer 应对哪些网站进行 SNI 伪造 以及如何伪造，该文件可通过点击 Sheas Cealer 主窗口上的**伪造规则**按钮自动打开，有关如何如何编辑 Cealing-Host.json 的相关文档，请参阅 [Sheas Cealer Instruction](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Instruction#%E7%BC%96%E8%BE%91%E4%BC%AA%E9%80%A0%E8%A7%84%E5%88%99)

3. **内置伪造规则**: 即 Sheas Cealer 初次安装时内置的伪造规则，Sheas Cealer 自动更新时不会覆盖已有的伪造规则，因此如果有更新伪造规则的需要应手动覆盖或修改

4. **Cealing Host 存储库**: 即[该存储库](https://github.com/SpaceTimee/Cealing-Host)，用于管理最新的内置伪造规则，Sheas Cealer 每次发行新版时将同步使用该存储库的内置伪造规则

5. **代理规则**: 即 Sheas Cealer 安装根目录下的 config.yaml 配置文件，用于控制 内置 Clash (Cealing-Clash.exe) 的代理行为，该文件可通过点击 Sheas Cealer 主窗口上的**代理规则**按钮自动打开，有关如何如何编辑 config.yaml 的相关文档，请参阅 [Clash Configuration](https://github.com/Dreamacro/clash/wiki/configuration)

> 注: 代理规则仅用于方便用户自己解决端口冲突等问题，如果你通过配置代理规则的方式来实现正向代理，即代表你已知晓并愿意承担该行为所带来的法律风险，并承诺你所做的一切行为与开发者无关

6. **内置代理规则**: 即 Sheas Cealer 初次安装时内置的代理规则，与伪造规则相同，Sheas Cealer 自动更新时不会覆盖已有的代理规则