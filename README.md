# Zen Research Daily Dynamic Cover

这是 Zen Research 微信公众号日报封面的动态日期网页。

## 文件结构

- `index.html`：网页本体
- `zen_research_bg.jpg`：固定封面背景
- `.nojekyll`：GitHub Pages 兼容文件
- `.github/workflows/pages.yml`：GitHub Pages 自动部署
- `deploy_mac.command`：Mac 一键提交到 GitHub
- `deploy_windows.ps1`：Windows 一键提交到 GitHub

## 网页功能

- 默认按北京时间自动显示当天日期
- 日期格式：`开市日报 · YYYY.MM.DD`
- 可以手动改日期
- Mac / Windows 可直接下载 PNG
- iPhone / iPad 可通过系统分享菜单保存 PNG
- 页面保持打开时，北京时间跨日会自动更新

## 最简单的 Mac 部署方式

把这个文件夹解压后，在 Terminal 里进入文件夹：

```bash
cd ~/Downloads/zen_research_repo_ready
```

然后运行：

```bash
chmod +x deploy_mac.command
./deploy_mac.command
```

脚本会自动把文件推送到：

```text
https://github.com/jfojellyfish-glitch/zen-research-cover
```

第一次使用 GitHub 时，Mac 可能会要求你在浏览器登录 GitHub。

## 手动 Git 方式

如果你不想用脚本：

```bash
git clone https://github.com/jfojellyfish-glitch/zen-research-cover.git
cd zen-research-cover
```

然后把这个包里的所有文件复制进刚刚 clone 下来的 `zen-research-cover` 文件夹，再运行：

```bash
git add -A
git commit -m "Update Zen Research cover"
git push origin main
```

Push 成功后，GitHub Actions 会自动部署 Pages。

最终网页地址应为：

```text
https://jfojellyfish-glitch.github.io/zen-research-cover/
```

如果网页刚部署完暂时显示 404，通常等几十秒后刷新即可。
