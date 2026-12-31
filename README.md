# 文枢 DocCraft

本地文档工作台：在同一窗口打开、阅读、批注和有限改字 PDF / OFD，Markdown 与文本写回原文件；文件默认留在本机。

**安装（签名并公证的 macOS 通用包）**

当前持续更新入口是 **1.1.5**。GitHub 标签仍是 `v1.1.4`，安装包文件名和下载地址保持不变，请从最新 Release 下载：

- 磁盘映像：[DocCraft-macos-universal.dmg](https://github.com/zhyr/DocCraft-release/releases/latest/download/DocCraft-macos-universal.dmg)
- 通用压缩包：[DocCraft-macos-universal.zip](https://github.com/zhyr/DocCraft-release/releases/latest/download/DocCraft-macos-universal.zip)
- 发布页：[DocCraft 1.1.5 · 持续更新入口](https://github.com/zhyr/DocCraft-release/releases/latest)
- 系统要求：macOS 14.4 或更新；Apple 芯片与 Intel 通用

macOS 12、13 以及 14.0 到 14.3 请安装已冻结的 [1.0.40](https://github.com/zhyr/DocCraft-release/releases/tag/v1.0.40)。

1. 打开下载的磁盘映像，或解压压缩包。
2. 把 `DocCraft.app` 拖进「应用程序」。不要在「下载」文件夹里直接运行。
3. 第一次打开时，macOS 会做 Gatekeeper 校验，按提示确认即可。

- 演示：[观看使用演示](https://github.com/zhyr/DocCraft-release/releases/download/media/DocCraft-阅粒读伴-使用演示.mp4) · [中文产品演示](https://github.com/zhyr/DocCraft-release/releases/download/media/DocCraft-v10-main-中文.mp4) · [演示素材发布页](https://github.com/zhyr/DocCraft-release/releases/tag/media) · [演示说明](docs/demo.md)

![文枢 DocCraft 演示：打开一份 PDF，真实文档、四页、中文正文与表格](docs/media/doccraft-demo.gif)

演示 GIF 与使用演示成片录自 1.0.35 真实界面，用来看打开、翻页、页内查找和阅粒读伴的主流程。帮助截图同样来自 1.0.35。当前安装包是 1.1.5，后续版本增加了内容核对、代码模式和搜索改进，以当前包和 [1.1.5 更新说明](docs/更新说明-1.1.5.md) 为准。

- 文件默认留在本机，打开、批注、保存和导出不上传。
- PDF / OFD 在同一窗口浏览和版式处理；Markdown 与文本改完写回原文件。
- 阅粒读伴只请求你自己配置的模型端点，回答会标出页码。

## 它能做什么

- 打开 PDF、OFD、Markdown、纯文本、CSV、RTF、JSON / YAML / XML 与常见代码文件；Word、表格、演示、WPS 和电子书可以预览
- PDF 可批注、签署；条件允许时双击改正文。OFD 可阅读、批注和导出，就地改字走文本框
- Markdown 预览与源码写回；TXT / CSV / 代码文件按源码保存
- 文枢搜索按文件名和正文检索本机文档，检索在本机完成
- 导出 PDF、Word、Excel、CSV、OFD、HTML、图片或 Markdown，不改原稿
- 安装包内置 `doccraft-mcp`，可供本机 agent 读取和按规则写回文档

边界也写在发布说明里：没有段落排版；PPTX 只读；DOCX / XLSX 保存是另存副本；OFD 写回保留视觉、不保留原文字对象。试用 14 天后，打开、阅读、批注、签署、导出和文档内查找仍可用；文档搜索、阅粒读伴、翻译和 MCP 需要激活。

更完整的使用说明见：

- [产品介绍与使用指南](docs/产品介绍与使用指南.md)
- [新手帮助（含界面截图）](docs/help/README.md)
- [演示说明](docs/demo.md)
- [1.1.5 更新说明](docs/更新说明-1.1.5.md)
- [文枢文档搜索](docs/文枢文档搜索-产品说明.md)
- [MCP 服务](docs/mcp-service.md)
- [DocCraft 是什么](docs/community/01-DocCraft是什么.md)
- [怎么开始：打开、批注与保存](docs/community/02-怎么开始打开批注与保存.md)
- [阅读助手与导出](docs/community/03-阅读助手与导出.md)

## 反馈

试用后请留下一手反馈：

- 一句话试用反馈：[试用反馈模板](https://github.com/zhyr/DocCraft-release/issues/new?template=trial-feedback.yml)
- 缺陷报告：[Bug 报告模板](https://github.com/zhyr/DocCraft-release/issues/new?template=bug-report.yml)
- 讨论：[GitHub Discussions](https://github.com/zhyr/DocCraft-release/discussions)
- 社区页：<https://haxitag.com/community/doccraft>

## 本仓库提供什么

本仓库只提供安装包、演示、文档和说明。源码不在这里，也不以开源许可证分发应用本身。

历史归档仓库的原 README、许可文件与 Git 提交历史保留在本仓库，仅作为历史资料；不代表当前版本的兼容性或软件许可。

- [历史文档](archive/doccraft-releases/README.md)
- [历史版本 1.0.38](https://github.com/zhyr/DocCraft-release/releases/tag/v1.0.38)
- [反馈说明](CONTRIBUTING.md)

## English

DocCraft is a local document workbench for macOS. This repository hosts the installer, demos, and user documentation. Application source is not published here.

- macOS 14.4 or later: [rolling release, currently 1.1.5](https://github.com/zhyr/DocCraft-release/releases/latest) — [DMG](https://github.com/zhyr/DocCraft-release/releases/latest/download/DocCraft-macos-universal.dmg) · [ZIP](https://github.com/zhyr/DocCraft-release/releases/latest/download/DocCraft-macos-universal.zip)
- macOS 12, 13, or 14.0–14.3: frozen [1.0.40](https://github.com/zhyr/DocCraft-release/releases/tag/v1.0.40)
- Drag `DocCraft.app` into Applications. Do not launch it from Downloads.
- Community: <https://haxitag.com/community/doccraft>
