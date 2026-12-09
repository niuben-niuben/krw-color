# 假面骑士 W · 彩色立绘（GitHub Pages 站点）

- `index.html`：627 张彩图的总览（搜索 / 分类 / 点开看大图）
- `img/0001.jpg … 0627.jpg`：520px 缩略图，共约 24 MB
- 图片按 09_彩色立绘 的顺序编号，原始文件名与尺寸写在 index.html 内嵌数据里

## 推上去

```bash
cd "D:\假面骑士\08_W图库\_github站点"
git init
git add .
git commit -m "feat: Kamen Rider W color illustrations"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

推送后在仓库 Settings → Pages → Source 选 `Deploy from a branch` → `main` / `(root)` → Save。
一两分钟后站点地址为：

```
https://<你的用户名>.github.io/<仓库名>/
```

单张图链格式：

```
https://<你的用户名>.github.io/<仓库名>/img/0001.jpg
```

## 注意

- 本目录是**缩略图版**（520px）。原图 2.06 GB，GitHub 单文件上限 100 MB、仓库建议 <1 GB，
  要放原图必须用 Git LFS，且免费额度只有 1 GB 存储 + 1 GB 流量。
- 图源包含漫画扫描与角色形象，公开仓库请注意版权与使用范围，建议设为 **Private** 仓库
  （Private 仓库的 Pages 需要 Pro 账号；想公开用 Pages 就得公开仓库）。
