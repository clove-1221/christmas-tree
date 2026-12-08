# 🎄 christmas-tree-v17.6 · Grand Luxury Tree v17.6.5

单文件 Three.js + MediaPipe 手势控制圣诞树。**整站只有一个 `index.html`**（约 66 KB），无需构建、无需 npm、无后端。

- 🌐 线上地址：**https://clove-1221.github.io/christmas-tree/**
- 本仓库：https://github.com/clove-1221/christmas-tree
- 上游出处：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)
- 依赖均走公网 CDN：three@0.160.0、@mediapipe/tasks-vision@0.10.3、Google Fonts
- 桌面端截图：`preview.png`　移动端截图：`preview-mobile.png`

## 本地预览

不能直接双击 `index.html`（ES module + importmap 在 `file://` 下会被浏览器拦截），必须起一个本地 HTTP 服务：

```bash
python -m http.server 8000
# 然后打开 http://127.0.0.1:8000/
```

## 部署到 GitHub Pages

1. 在 GitHub 新建一个公开仓库（例如 `christmas-tree`），**不要**勾选自动生成 README。
2. 在本目录执行（把 `你的用户名` 换成自己的）：

```bash
git init
git add .
git commit -m "🎄 Christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/你的用户名/christmas-tree.git
git push -u origin main
```

3. 仓库 → **Settings → Pages** → Source 选 **Deploy from a branch**，Branch 选 `main` / `(root)` → Save。
4. 等 1 分钟左右，访问：`https://你的用户名.github.io/christmas-tree/`

> `.nojekyll` 已内置，避免 GitHub Pages 走 Jekyll 处理流程。
> 摄像头手势需要授予权限，而浏览器只允许 **HTTPS 或 localhost** 调用摄像头——GitHub Pages 自带 HTTPS，所以线上可用，本地用 `127.0.0.1` 也可用。

## 交互

| 操作 | 说明 |
| --- | --- |
| `Space` | 聚合（树形态） |
| `Z` | 散开（星云形态） |
| `X` | 抓取照片挂到树上 |
| 手势 | 握拳成树、张掌散开、比心亮爱心（需摄像头） |
| 鼠标拖拽 / 方向键 | 旋转视角 |
| 左侧面板 | 祝福语录文字、字体风格、字号颜色、粒子密度、雪花、背景音乐 |

支持上传照片和本地 mp3，内容仅保留在浏览器内存中，不会上传到任何服务器。

## 可选微调

- 改默认祝福语：搜索 `id="input-line1"` / `id="input-line2"` 的 `value`，以及 `#display-line1` / `#display-line2` 的内联文本。
- 换 CDN 源：把 `cdn.jsdelivr.net` 换成 `unpkg.com`（importmap 与 MediaPipe wasm 两处）。
- 离线化：把 three 与 mediapipe 的 CDN 文件下载到本地，改写 importmap 与 `FilesetResolver.forVisionTasks()` 的路径。

## 版权

页面代码来自上游仓库，仅供个人使用；如需商用请自行确认原作者授权。
