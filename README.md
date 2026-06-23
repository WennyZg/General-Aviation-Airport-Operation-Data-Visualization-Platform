# 通航机场运营数据平台

这是一个可直接部署到 GitHub Pages 的静态网页工程，入口文件为 `index.html`。

## 文件结构

```text
.
├── index.html
├── assets/
│   ├── center-map.png
│   ├── logistics-chain-bg.png
│   ├── safety-map-bg.png
│   └── tourism-map.png
├── outputs/
│   └── 过程文件与检查截图
└── work/
    └── 本地浏览器检查缓存
```

## 本地预览

直接用浏览器打开 `index.html` 即可预览。

## GitHub Pages 部署

```bash
git init
git add index.html assets README.md .gitignore
git commit -m "Deploy airport dashboard"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

然后在 GitHub 仓库中进入 `Settings -> Pages`，选择：

```text
Source: Deploy from a branch
Branch: main
Folder: /root
```

保存后等待 1-3 分钟即可访问 GitHub Pages 地址。
