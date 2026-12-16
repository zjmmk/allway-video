# 把视频放到 GitHub Pages 上在线观看

本目录包含两个需要一起上传的文件：

- `index.html` —— 播放页面
- `欧为照明-十九载向未来-电子邀请函.mp4` —— 视频文件（页面已用 URL 编码引用它，**不要改名**）

## 上传步骤

1. 在 GitHub 新建一个仓库（例如 `invitation`），勾选 **Add a README file** 方便初始化。
2. 把目录里的 `index.html` 和那个 `.mp4` 文件一起上传到仓库**根目录**（不要只传 HTML，否则视频不会显示）。
3. 进入仓库 **Settings → Pages**：
   - **Build and deployment**
   - Source 选择 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)`，点击 Save。
4. 等 1～2 分钟部署完成，打开下面的地址即可观看：

   ```
   https://<你的用户名>.github.io/<仓库名>/
   ```

   例如用户名是 `zhangsan`、仓库名是 `invitation`：

   ```
   https://zhangsan.github.io/invitation/
   ```

## 注意事项

- **必须同时上传 mp4 文件**。GitHub Pages 只托管仓库里的静态文件，视频不会自动上传。
- 单个文件建议小于 **100 MB**（本视频约 13 MB，没问题）；仓库建议小于 1 GB，流量超限会被限速。
- 仓库可以是 Public；Private 仓库需要 GitHub Pro/Team 等付费方案才能用 Pages。
- GitHub Pages 对视频的**拖动进度条（跳转播放位置）支持不稳定**，这是平台限制，不是页面问题；从头播放正常。
- 如果中文文件名在某些环境下访问异常：把 mp4 改名为 `video.mp4`，并把 `index.html` 里两处 `.mp4` 的 `src`/`href` 改成 `video.mp4`。
- 修改文件后推送到 `main` 分支，Pages 会自动重新部署。

## 本地预览

在本目录执行：

```bash
python3 -m http.server 8000
```

然后浏览器打开 `http://localhost:8000/`。
