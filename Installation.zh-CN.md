[English](Installation) | **简体中文**

# 安装

[首页](Home.zh-CN) · [使用](Usage.zh-CN) · [常见问题](FAQ.zh-CN)

QR Studio 是纯静态网页应用。日常使用无需安装任何东西 —— 直接打开在线版本 https://nuoyax.github.io/qr-studio/ 即可。只有当你需要本地运行、修改或自行部署时，才需要在本地安装。

## 前置条件

- Node.js **18+**（已在 Node 22 上测试）
- npm 9+

## 安装与运行

以下命令与 `package.json` 中的脚本完全一致：

```bash
# 安装依赖
npm install

# 启动开发服务器（http://localhost:5173）
npm run dev

# 类型检查 + 生产构建
npm run build

# 本地预览生产构建
npm run preview
```

| 脚本 | 实际命令 | 用途 |
| --- | --- | --- |
| `npm run dev` | `vite` | 启动开发服务器，地址 http://localhost:5173 |
| `npm run build` | `tsc -b && vite build` | 先类型检查，再进行生产构建 |
| `npm run preview` | `vite preview` | 本地预览生产构建 |
| `npm test` | `vitest run` | 运行一次测试 |
| `npm run test:watch` | `vitest` | 监听模式运行测试 |
| `npm run lint` | `eslint .` | 对源码执行 lint |

## 构建产物

生产构建输出到 `dist/` 目录。Vite 配置使用 `base: "./"`（相对路径基准），因此构建后的站点可以直接部署在子路径下，例如 GitHub Pages 的项目页面。

## 部署

### GitHub Pages（自动）

推送到 `master` / `main`（或手动触发工作流）会触发 `.github/workflows/deploy.yml`，它会：

1. 安装依赖（`npm ci`）。
2. 构建生产产物（`npm run build`）。
3. 将 `dist/` 作为 Pages 产物上传并部署到 GitHub Pages。

发布后的站点地址为 https://nuoyax.github.io/qr-studio/。

### 任意静态托管

由于应用完全在客户端运行，你可以把 `dist/` 的内容部署到任意静态托管服务 —— GitHub Pages、Netlify、Vercel、Nginx 等均可。

## 发布 Release

推送版本标签（`v1.0.0`、`v1.1.0-rc.1`…）会触发 `.github/workflows/release.yml`，它会：

1. 构建生产产物（`npm run build`）。
2. 将 `dist/` 打包为 `qr-studio-<tag>.zip`。
3. 生成 SHA256 校验文件（`checksums-sha256.txt`）。
4. 创建 GitHub Release 并附上 zip 与校验文件，自动生成发布说明（自上个标签以来的提交日志）。含 `-` 的标签会被标记为预发布。

```bash
# 创建并推送标签以发布
git tag v1.1.0
git push origin v1.1.0
```

产物会出现在 GitHub 仓库的 **Releases** 页面。

## 卸载

在线版本无需卸载。本地克隆的仓库直接删除目录即可（连同其中的 `node_modules/` 与 `dist/` 文件夹）。
