## 0. 前期准备
1. 安装较新版本的 [Windows](https://www.microsoft.com/zh-cn/software-download) & [Visual Studio](https://visualstudio.microsoft.com/zh-hans/downloads) & [.Net8 开发环境](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) 并适当配置
2. 克隆本项目

## 1. 填充 Sheas-Core.dll & Ona-Core.dll
1. 安装对应版本的 Sheas Cealer
2. 在安装目录下找到 Sheas-Core.dll 和 Ona-Core.dll
3. 在 Sheas-Cealer 项目的依赖项中引用这些文件

## 2. 填充 Cealing-Nginx.exe & Cealing-Mihomo.exe (可选，用于激活全局代理功能)
1. 下载 Nginx 可执行文件并重命名为 Cealing-Nginx.exe
2. 下载 Mihomo 可执行文件并重命名为 Cealing-Mihomo.exe
3. 将 Cealing-Nginx.exe 和 Cealing-Mihomo.exe 放置在 Sheas-Cealer.exe 的生成目录下

## 3. 构建 Sheas-Cealer.exe
1. 还原 Sheas-Cealer 项目所需的 Nuget 包
2. 编译 Sheas-Cealer 项目并生成即可