# flutter-sudoku

<div align="center"><img alt="Visual Studio" src="https://img.shields.io/badge/IDE-Visual_Studio-67508e"> <img alt="C++ project" src="https://img.shields.io/badge/Project-C%2B%2B-35628a"></div>

[查看工程](#查看工程) / [补充源码](#补充源码) / [许可](#许可)

当前仓库只包含 Visual Studio C++ 工程骨架。项目文件中没有列出可编译的 C++ 源文件，仓库中也没有 Flutter 的 `pubspec.yaml` 和 `lib/main.dart`。现有文件无法构建或运行数独游戏。

## 查看工程

| 文件 | 内容 |
| --- | --- |
| [Project2.slnx](Project2.slnx) | Visual Studio 解决方案，指向下方的 C++ 工程 |
| [Project2/Project2.vcxproj](Project2/Project2.vcxproj) | 应用程序项目，指定 `v145` 工具集 |
| [Project2/Project2.vcxproj.filters](Project2/Project2.vcxproj.filters) | 解决方案资源管理器中的文件分组 |

用支持 `.slnx` 格式并安装了 C++ 工作负载的 Visual Studio 打开解决方案，即可查看项目属性。只想确认它引用了哪个项目时，在仓库根目录执行以下 PowerShell 命令即可。

```powershell
Get-Content -LiteralPath .\Project2.slnx
```

## 补充源码

如果补充的是 Flutter 项目，请一并提交依赖清单和 Dart 入口文件。如果继续使用现有 C++ 工程，请把源文件加入项目并记录构建步骤。提交前请确认单独检出仓库即可找到所有必要源文件，排除 IDE 缓存和本机生成的构建记录。

## 许可

仓库未附许可证文件。复用前请向作者确认授权范围。
