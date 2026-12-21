# DocCraft 安装包

本仓库只用于分发 DocCraft 的 macOS 安装包，源码不在此仓库。

## 该下载哪个版本

| 系统版本 | 使用版本 | 说明 |
|---|---|---|
| macOS 12、13，以及 14.0 到 14.3 | [1.0.40](https://github.com/zhyr/DocCraft-release/releases/tag/v1.0.40) | 已冻结，不再更新 |
| macOS 14.4 及更高 | [1.1.4](https://github.com/zhyr/DocCraft-release/releases/tag/v1.1.4) | 唯一持续更新的版本 |

1.1.4 发布新版本时只替换该 Release 内的安装包，不再新增 Release；1.0.40 保持原样。

## 安装

每个 Release 提供两个文件，内容一致：

- `DocCraft-macos-universal.dmg`：打开后把 DocCraft.app 拖进「应用程序」
- `DocCraft-macos-universal.zip`：解压得到 DocCraft.app

两者均为 Universal（Apple 芯片 + Intel），已用 Developer ID 签名、通过 Apple 公证并附票据。
