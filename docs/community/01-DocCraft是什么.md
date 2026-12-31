# DocCraft 是什么、能做什么

基于 DocCraft 桌面版（当前对外安装包见 [DocCraft-release](https://github.com/zhyr/DocCraft-release)）。

## 一句话

DocCraft 是本地优先的文档工作台：PDF / OFD 在同一应用里浏览和版式编辑；Markdown 与纯文本改源码；Word / PPT / Excel 先预览，改内容时交给本机已安装的办公软件。文件默认留在你的电脑，打开、批注、转换、保存不上传到云端。

## 适合谁

- 公文、合同、档案：要批注、图章、打印、归档  
- 同时处理 PDF、OFD、Markdown 和 Office 文件的人  
- 需要侧边阅读助手，但不想把整份文件交给陌生云厂商的人  

## 你能做的事

| 你要的结果 | 在 DocCraft 里怎么落地 |
|------------|------------------------|
| 打开版式文档 | PDF、OFD：翻页、缩放、搜索、缩略图、大纲 |
| 版式编辑 | 文本/图片/链接/形状、高亮批注、图章签名、水印页码、遮盖 |
| 改 Markdown / 文本 | 预览 ↔ 源码编辑；保存后回预览 |
| 看 Office 文件 | DOC/DOCX、PPT/PPTX、XLS/XLSX、CSV 等先预览 |
| 真正改 Office | 交给本机 Word / PowerPoint / Excel（或 Pages / Keynote / Numbers） |
| 导出与处理 | 合并拆分、压缩、加解密、导出图片/Markdown/Word 等 |
| 边读边问 | 侧边 Copilot：查找 / 总结 / 理解·翻译·追问 |

## 和「只读 PDF 阅读器」的差别

只读阅读器擅长翻页。DocCraft 把**版式编辑、批注会话、多格式预览、本机办公软件接力、可选 AI 助手**放在同一窗口；批注按文件内容指纹关联，文件字节变了不会瞎套旧批注。

## 本地与 AI 边界

- 浏览、编辑、转换默认本机完成。  
- Copilot 按技能取样或按问句选页再请求你配置的模型；状态栏会标明送了哪些页。  
- 设置里按服务商填 Base URL 与 API Key（阅粒云、DeepSeek、Ollama、智谱等各自独立）；KGM 仅在本机对应端口已启动时可用。  

## 怎么获取

安装包免费提供（不公开源码包）：

https://github.com/zhyr/DocCraft-release

当前包是 macOS 通用版（Apple 芯片 + Intel）。把 `DocCraft.app` 拖到「应用程序」即可。校验值见该版本 Release 说明。

## 接着读

- [怎么开始：打开、批注与保存](https://haxitag.com/community/doccraft)  
- [阅读助手与导出怎么用](https://haxitag.com/community/doccraft)  
