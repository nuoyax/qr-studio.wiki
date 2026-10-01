[English](Home) | **简体中文**

# QR Studio

QR Studio 是一款浏览器端的二维码**生成与解码**工具，支持批量生成、粘贴图片解码、摄像头实时扫码，以及 XLSX 导入导出。全部处理均在浏览器内完成，数据不会上传到任何服务器。基于 React + TypeScript + Vite 构建。

## 页面导航

| 页面 | 内容 |
| --- | --- |
| [安装](Installation.zh-CN) | 前置条件、安装与构建命令、开发服务器、构建产物、部署与发布 |
| [使用](Usage.zh-CN) | 生成流程（模板、样式、批量）、解码流程、历史记录、使用技巧 |
| [常见问题](FAQ.zh-CN) | 是否免费？需要服务器吗？浏览器支持？能否离线？许可证？如何反馈问题？ |

## 主要功能

### 生成
- 单个二维码 — 将任意文本或链接生成为二维码，实时预览。
- 结构化模板 — 网址、Wi-Fi、名片（vCard）、短信、邮件、电话、地理位置，通过表单直接生成，无需手写格式。
- 样式化二维码 — 码点可选方块 / 圆角 / 圆点，可自定义定位点（码眼）颜色，并支持居中嵌入 Logo（嵌入时纠错等级自动提升至 H 以补偿遮挡）。
- 批量生成 — 粘贴多行内容，或从 XLSX / TXT / CSV 导入，一键批量生成。
- 可定制尺寸、纠错等级（L/M/Q/H）、边距、前景色与背景色。
- 单独下载每个 PNG、将全部打包为 ZIP 下载，或将内容列表导出为 XLSX。
- 单个纯文本二维码支持 SVG 导出（矢量、可缩放）。

### 解码
- 单张图片 — 选择图片文件，识别其中的二维码。
- 粘贴图片 — 复制截图或图片，在「解码」页任意位置按 Ctrl+V 即可立即识别。
- 摄像头扫码 — 用设备摄像头实时扫描二维码（多摄像头设备可前后切换），识别到即自动停止。
- 批量解码 — 拖拽或一次选择多张图片，结果以表格列出。
- 导出 — 复制任意解码结果到剪贴板，或将全部结果导出为 XLSX（文件名、解码文本、状态）。

### 通用
- 完全本地运行 — 所有处理均在浏览器内完成，数据不会上传到任何服务器。
- 中英双语 — 默认英文，可切换简体中文，并记住你的选择。
- 深色模式 — 首次访问自动跟随系统，切换后记住选择。
- 历史记录 — 本地保存最近的生成与解码记录，可恢复、清除或导出为 CSV / JSON。
- 响应式布局，桌面与移动端均可用。

## 技术栈

| 层级 | 选择 |
| --- | --- |
| 框架 | React 18 |
| 语言 | TypeScript 5 |
| 构建工具 | Vite 6 |
| 二维码生成 | `qrcode` |
| 二维码解码 | `jsqr` |
| 表格处理 | `xlsx`（SheetJS） |
| ZIP 打包 | `jszip` |

## 截图

| | |
| :--: | :--: |
| **生成 — 单个（浅色）**<br>![生成单个](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-single.png) | **生成 — 深色模式**<br>![生成深色](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-dark.png) |
| **Wi-Fi 模板**<br>![Wi-Fi](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-wifi.png) | **批量生成**<br>![批量](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-batch.png) |
| **解码**<br>![解码](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/decode.png) | **中文界面**<br>![中文](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-zh.png) |

## 相关链接

- 仓库：https://github.com/nuoyax/qr-studio
- 在线应用：https://nuoyax.github.io/qr-studio/
- 更新日志：https://github.com/nuoyax/qr-studio/blob/master/CHANGELOG.md

## 许可证

MIT — 见 https://github.com/nuoyax/qr-studio/blob/master/LICENSE
