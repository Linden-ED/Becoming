# My Personal Workbench — GitHub Pages 部署包

这个文件夹已经是**可直接部署的静态站点根目录**，不需要构建、不需要 npm、不需要服务端。

## 目录结构

```
index.html          入口页面（原 personal-workbench.html，内容未改动）
.nojekyll           禁用 Jekyll 处理，避免文件被忽略 / 部署变慢
fonts/              2 个本地字体（京华老宋体、方正FW筑紫明朝简L）
media-covers/       134 张封面图
media-audio/        35 首音频
pets-media/         3 张宠物图片
README.md           本说明文件
```

所有资源都是 `./` 开头的相对路径，因此部署为
`https://<用户名>.github.io/`（用户主页）或
`https://<用户名>.github.io/<仓库名>/`（项目页）都能正常加载。

## 部署步骤

1. 在 GitHub 新建一个公开仓库（例如 `workbench`）。
2. 把**本文件夹里的全部内容**（包括 `.nojekyll` 这个隐藏文件）推到仓库根目录：
   ```
   cd github-pages-deploy
   git init
   git add -A
   git commit -m "Deploy workbench"
   git branch -M main
   git remote add origin https://github.com/<用户名>/<仓库名>.git
   git push -u origin main
   ```
   也可以在仓库网页上用 "Add file → Upload files" 把全部文件拖拽上传。
3. 仓库 → **Settings → Pages** → Build and deployment →
   **Deploy from a branch** → Branch 选 `main` / `(root)` → Save。
4. 等待 1–2 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。

> 若想放在 `/docs` 下，把整个文件夹改名为 `docs` 放进仓库，并在第 3 步把目录选成 `/docs`。

## 注意事项

- 站点数据存在浏览器 `localStorage` 与 `IndexedDB` 里，**不会随仓库同步**；换设备、换浏览器、
  或把本地 `file://` 页面的数据搬到线上站点，需要用页面内的
  **Settings → Download full backup / Upload & import local data** 导出导入 JSON。
- 侧边栏底部（或顶栏）的齿轮打开 **Settings**：支持选择／拖拽／粘贴备份文件上传导入，
  导入前可预览并勾选 workspace、选择「合并」或「整体替换」，还能撤销上一次导入、
  查看存储占用、设置显示名与起始视图、清空全部数据。备份为 v2 格式
  （含 4 个媒体库的照片／音频／EPUB／宠物视频），同时兼容旧版 Explore 页脚导出的 v1 备份。
- **封面资源包**：`Settings → Download cover asset pack` 会把 Culture 数据引用的 134 张封面
  打成 zip；本地工程里也直接提供 `../workbench-covers.zip`，解压后让 `media-covers/` 与
  `index.html` 同级即可。zip 只含站点图片、不含任何浏览器数据，上传／覆盖不会改动已导入的记录。
  本地 `file://` 页面受浏览器安全限制读不到站点图片，请用现成的 zip（或经本地 http 服务打开页面后再导出）。
- 页面标题字体走 Google Fonts CDN（`fonts.googleapis.com`），离线时会自动回退到系统字体，
  不影响功能；阅读器字体是本地文件，完全离线可用。
- 音频与字体合计约 326 MB，未超过 GitHub Pages 的站点大小建议上限（1 GB），
  但首次 `git push` 会较慢；单个文件最大约 30 MB，低于 100 MB 硬限制。
- `pets-media/` 里 8 个示例附件（如 `mochi-vaccine-book.jpg`、`biscuit-park.mp4`）在原始项目中
  就不存在，属于演示数据里预留的路径，不影响页面渲染和部署；本地打开时同样是缺失状态。
  如需补齐，把同名文件放进 `pets-media/` 后重新推送即可。
