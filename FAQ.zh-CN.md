[English](FAQ) | **简体中文**

# 常见问题

[首页](Home.zh-CN) · [安装](Installation.zh-CN) · [使用](Usage.zh-CN)

## 是否免费？

免费。QR Studio 以 MIT 许可证发布，代码中不包含账号、付费套餐或服务端服务。

## 需要服务器吗？我的数据会被上传吗？

不需要，也不会。应用完全在客户端运行 —— 生成与解码都在浏览器内完成，数据不会上传到任何服务器。生成/解码记录保存在浏览器的 `localStorage` 中（历史记录上限 50 条），不会离开你的设备。

## 支持哪些浏览器？

项目未给出明确的浏览器支持列表。应用基于 Vite 6 构建，面向启用 JavaScript 的现代浏览器（应用的元数据中如此声明）。使用平台 API 的功能另有额外要求：

| 功能 | 要求 |
| --- | --- |
| 摄像头扫码 | 浏览器提供 `getUserMedia`（摄像头），且页面通过 HTTPS 或 `localhost` 访问 |
| 粘贴图片解码 | 浏览器支持剪贴板粘贴事件 |
| 深色模式 / 语言 / 历史记录 | 浏览器可用 `localStorage` |

若某个浏览器 API 不可用，对应功能将无法使用，其余功能不受影响。

## 能否离线使用？

所有处理都在浏览器本地完成，但项目未包含 Service Worker 或 PWA 清单，因此在线页面本身不会被缓存以供离线访问 —— 首次加载仍需要网络连接。本地构建后通过 `localhost` 或任意静态托管访问时，情况相同。

## 许可证是什么？

MIT。见仓库中的 `LICENSE` 文件 —— 版权归 (c) 2026 halo。

## 如何反馈 Bug 或提出功能建议？

在 GitHub 上提交 issue：https://github.com/nuoyax/qr-studio/issues

仓库未提供 issue 或 pull request 模板，请尽量附上浏览器及版本、操作步骤，以及预期结果与实际结果。

## 在哪里查看版本历史？

见仓库中的 `CHANGELOG.md`：https://github.com/nuoyax/qr-studio/blob/master/CHANGELOG.md

## 可以自行部署吗？

可以。运行 `npm run build`，将 `dist/` 的内容部署到任意静态托管服务即可。详见 [安装](Installation.zh-CN)。
